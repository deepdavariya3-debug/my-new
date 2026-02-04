import streamlit as st
import pandas as pd
import plotly.express as px
from fpdf import FPDF
import datetime

st.set_page_config(page_title="Pro Business Dashboard", page_icon="📊", layout="wide")

# --- 1. PDF FUNCTION ---
def create_pdf(kpi_data, dataframe):
    pdf = FPDF()
    pdf.add_page()
    pdf.set_font("Arial", 'B', 16)
    pdf.cell(0, 10, "Business Report", 0, 1, 'C')
    pdf.set_font("Arial", '', 12)
    pdf.ln(10)
    
    pdf.cell(0, 10, f"Total Sales: {kpi_data['sales']:,.0f}", 0, 1)
    pdf.cell(0, 10, f"Total Profit: {kpi_data['profit']:,.0f}", 0, 1)
    pdf.cell(0, 10, f"Top Category: {kpi_data['top_product']}", 0, 1)
    
    pdf.ln(5)
    clean_text = "This is an automated report generated from the uploaded data."
    pdf.multi_cell(0, 10, clean_text)
    return pdf.output(dest='S').encode('latin-1')

# --- 2. SIDEBAR (SMART UPLOAD) ---
st.sidebar.header("📂 Data Settings")
uploaded_file = st.sidebar.file_uploader("Upload CSV File", type=["csv"])

# જો ફાઈલ ન હોય તો ડેમો ડેટા
if uploaded_file is None:
    st.info("👈 કૃપા કરીને સાઈડબારમાંથી CSV ફાઈલ અપલોડ કરો.")
    st.stop() # અહીં કોડ અટકી જશે જ્યાં સુધી ફાઈલ ન આવે

# ફાઈલ હોય તો આગળ વધો
data = pd.read_csv(uploaded_file)
columns = data.columns.tolist()

st.sidebar.subheader("🔗 Column Mapping (મહત્વનું!)")
st.sidebar.info("તમારી ફાઈલના કોલમ પસંદ કરો:")

# ડ્રોપડાઉન મેનુ (આનાથી એરર જતી રહેશે)
date_col = st.sidebar.selectbox("Date Column કયો છે?", options=columns)
cat_col = st.sidebar.selectbox("Category Column કયો છે?", options=columns)
sales_col = st.sidebar.selectbox("Sales (વેચાણ) Column કયો છે?", options=columns)
profit_col = st.sidebar.selectbox("Profit (નફો) Column કયો છે?", options=columns)

# --- 3. DASHBOARD LOGIC ---
# તારીખનું સેટિંગ
if date_col:
    data[date_col] = pd.to_datetime(data[date_col], errors='coerce')
    min_date = data[date_col].min()
    max_date = data[date_col].max()
    
    st.sidebar.subheader("📅 Date Filter")
    if pd.notnull(min_date) and pd.notnull(max_date):
        start_date = st.sidebar.date_input("Start Date", min_date)
        end_date = st.sidebar.date_input("End Date", max_date)
        mask = (data[date_col] >= pd.to_datetime(start_date)) & (data[date_col] <= pd.to_datetime(end_date))
        filtered_data = data.loc[mask]
    else:
        filtered_data = data
else:
    filtered_data = data

# --- 4. VISUALS ---
st.title("📊 Dynamic Dashboard")

if len(filtered_data) > 0:
    # ગણતરી (ડાયરેક્ટ નામની જગ્યાએ વેરિએબલ વાપર્યા)
    total_sales = filtered_data[sales_col].sum()
    total_profit = filtered_data[profit_col].sum()
    top_product = filtered_data.groupby(cat_col)[sales_col].sum().idxmax()

    c1, c2, c3 = st.columns(3)
    c1.metric("💰 Total Sales", f"{total_sales:,.0f}")
    c2.metric("💸 Total Profit", f"{total_profit:,.0f}")
    c3.metric("🏆 Top Item", str(top_product))

    st.divider()

    col_chart1, col_chart2 = st.columns(2)
    with col_chart1:
        st.subheader("Sales by Category")
        # ગ્રાફમાં પણ ડાયરેક્ટ સિલેક્શન
        fig1 = px.bar(filtered_data, x=cat_col, y=sales_col, color=cat_col)
        st.plotly_chart(fig1, use_container_width=True)

    with col_chart2:
        st.subheader("Profit Analysis")
        fig2 = px.pie(filtered_data, names=cat_col, values=profit_col)
        st.plotly_chart(fig2, use_container_width=True)

    # --- 5. DOWNLOAD PDF ---
    st.divider()
    if st.button("Generate Report 📄"):
        kpi = {'sales': total_sales, 'profit': total_profit, 'top_product': str(top_product)}
        pdf_bytes = create_pdf(kpi, filtered_data)
        st.download_button("📥 Download PDF", pdf_bytes, "Report.pdf", "application/pdf")

else:
    st.warning("પસંદ કરેલી તારીખમાં કોઈ ડેટા નથી.")