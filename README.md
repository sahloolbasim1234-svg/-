import streamlit as st
import sqlite3
import pandas as pd
import re

# 1. إعداد الصفحة وتنسيق الألوان لدعم العربية
st.set_page_config(page_title="متشابهات القرآن", layout="wide", page_icon="📖")

st.markdown("""
    <style>
    @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap');
    html, body, [class*="css"] {
        font-family: 'Cairo', sans-serif;
        direction: RTL;
        text-align: right;
    }
    .stMarkdown, .stTextInput, .stTextArea, .stSelectbox, .stButton {
        direction: RTL;
        text-align: right;
    }
    .stAlert { direction: RTL; }
    </style>
    """, unsafe_allow_html=True)

# 2. وظائف معالجة النصوص وقاعدة البيانات
def normalize_arabic(text):
    if not text: return ""
    text = re.sub("[إأآا]", "ا", text)
    text = re.sub("ة", "ه", text)
    text = re.sub("ى", "ي", text)
    text = re.sub(r"[\u064B-\u0652]", "", text) # إزالة التشكيل
    return text

def init_db():
    with sqlite3.connect('quran_mutashabihat.db') as conn:
        cursor = conn.cursor()
        cursor.execute('''CREATE TABLE IF NOT EXISTS Mutashabihat (
                            id INTEGER PRIMARY KEY AUTOINCREMENT,
                            keyword TEXT,
                            category TEXT,
                            v1_text TEXT, v1_info TEXT,
                            v2_text TEXT, v2_info TEXT,
                            rule_of_thumb TEXT)''')
        # التأكد من وجود عمود التصنيف في حال كانت القاعدة قديمة
        try: cursor.execute("ALTER TABLE Mutashabihat ADD COLUMN category TEXT")
        except: pass
        conn.commit()

init_db()

# 3. واجهة المستخدم الرئيسية
st.title("🕋 لوحة تحكم متشابهات القرآن الكريم")
st.markdown("---")

tab1, tab2 = st.tabs(["🔍 استعراض وبحث", "➕ إضافة موضع جديد"])

with tab1:
    with sqlite3.connect('quran_mutashabihat.db') as conn:
        df = pd.read_sql_query("SELECT * FROM Mutashabihat", conn)

    if not df.empty:
        col_search, col_cat = st.columns([2, 1])
        with col_search:
            search = st.text_input("🔍 ابحث (يدعم البحث الذكي بدون تشكيل أو همزات)...")
        with col_cat:
            cats = ["الكل"] + list(df['category'].unique())
            selected_cat = st.selectbox("📁 تصفية حسب التصنيف", cats)

        # تطبيق التصفية والبحث
        if selected_cat != "الكل":
            df = df[df['category'] == selected_cat]
        
        if search:
            search_norm = normalize_arabic(search)
            mask = df['keyword'].apply(normalize_arabic).str.contains(search_norm) | \
                   df['v1_text'].apply(normalize_arabic).str.contains(search_norm) | \
                   df['v2_text'].apply(normalize_arabic).str.contains(search_norm)
            df = df[mask]

        st.metric("عدد المواضع المعروضة", len(df))

        for _, row in df.iterrows():
            with st.expander(f"📍 {row['keyword']} | {row['category']} | {row['v1_info']}"):
                c1, c2 = st.columns(2)
                with c1:
                    st.info(f"**الموضع الأول:**\n\n{row['v1_text']}\n\n*({row['v1_info']})*")
                with c2:
                    st.success(f"**الموضع الثاني:**\n\n{row['v2_text']}\n\n*({row['v2_info']})*")
                
                st.warning(f"💡 **القاعدة الضابطة:** {row['rule_of_thumb']}")
                
                if st.button(f"🗑️ حذف", key=f"del_{row['id']}"):
                    with sqlite3.connect('quran_mutashabihat.db') as conn:
                        conn.cursor().execute("DELETE FROM Mutashabihat WHERE id=?", (row['id'],))
                    st.rerun()
        
        # زر التصدير
        csv = df.to_csv(index=False).encode('utf-8-sig')
        st.download_button("📥 تحميل النتائج (Excel/CSV)", csv, "mutashabihat.csv", "text/csv")
    else:
        st.info("قاعدة البيانات فارغة حالياً. انتقل لتبويب الإضافة.")

with tab2:
    st.subheader("إضافة موضع جديد")
    with st.form("add_form", clear_on_submit=True):
        col_top1, col_top2 = st.columns(2)
        with col_top1:
            kw = st.text_input("الكلمة المفتاحية (عنوان التشابه)")
        with col_top2:
            cat = st.selectbox("تصنيف الموضع", ["لفظي", "خواتيم آيات", "بدايات آيات", "قصص أنبياء", "أخرى"])
            
        c1, c2 = st.columns(2)
        with c1:
            t1 = st.text_area("نص الآية الأولى")
            i1 = st.text_input("السورة ورقم الآية (1)")
        with c2:
            t2 = st.text_area("نص الآية الثانية")
            i2 = st.text_input("السورة ورقم الآية (2)")
            
        rule = st.text_area("الرابط الذهني للضبط")
        
        if st.form_submit_button("💾 حفظ في قاعدة البيانات"):
            if kw and t1 and t2:
                with sqlite3.connect('quran_mutashabihat.db') as conn:
                    conn.cursor().execute("""INSERT INTO Mutashabihat 
                        (keyword, category, v1_text, v1_info, v2_text, v2_info, rule_of_thumb) 
                        VALUES (?,?,?,?,?,?,?)""", (kw, cat, t1, i1, t2, i2, rule))
                st.success("تم الحفظ بنجاح!")
                st.balloons()
            else:
                st.error("يرجى إكمال البيانات الأساسية.")
