# diagnosis_app.py
import random
import streamlit as st

# === ข้อมูลเคส ตัวอย่าง (เพิ่มหลายระดับความยาก) ===
CASES = {
    "easy": [
        {
            "id": 1,
            "name": "ผู้ป่วยชาย อายุ 23 ปี",
            "chief_complaint": "เจ็บคอ ไข้ต่ำๆ 2 วัน",
            "history": {
                "present": ["เจ็บคอเวลาพูด/กลืน", "ไม่มีหอบ", "ไม่มีเจ็บหน้าอก"],
                "past": ["ไม่มีโรคประจำตัว"],
                "social": ["ไม่สูบบุหรี่"]
            },
            "tests": {
                "Rapid strep test": {"cost": 100, "result": "ผลบวก"},
                "CBC": {"cost": 50, "result": "WBC สูงเล็กน้อย"},
            },
            "answer": "ทอนซิลอักเสบจากเชื้อ Streptococcus (Strep throat)"
        },
        {
            "id": 2,
            "name": "ผู้ป่วยหญิง อายุ 30 ปี",
            "chief_complaint": "ถ่ายเหลว 3 วัน",
            "history": {
                "present": ["มีถ่ายน้ำวันละ 6-7 ครั้ง", "มีปวดท้องบิด"],
                "past": ["ไม่มีโรคประจำตัว"],
                "social": ["ทานอาหารริมถนนก่อนป่วย 1 วัน"]
            },
            "tests": {
                "Stool exam": {"cost": 50, "result": "พบเชื้อแบคทีเรียบางชนิด"},
            },
            "answer": "อาหารเป็นพิษ (Acute gastroenteritis)"
        }
    ],
    "medium": [
        {
            "id": 3,
            "name": "ผู้ป่วยชาย อายุ 45 ปี",
            "chief_complaint": "เจ็บหน้าอกขณะออกแรง",
            "history": {
                "present": ["เจ็บแน่นกลางอก ร้าวไปแขนซ้าย", "หายเมื่อพัก"],
                "past": ["ความดันโลหิตสูง", "ไขมันสูง"],
                "social": ["สูบบุหรี่วันละ 1 ซอง"]
            },
            "tests": {
                "ECG": {"cost": 150, "result": "ST depression ขณะ exercise"},
                "Troponin": {"cost": 200, "result": "ปกติ"},
            },
            "answer": "โรคหลอดเลือดหัวใจตีบ (Stable angina)"
        },
        {
            "id": 4,
            "name": "ผู้ป่วยหญิง อายุ 60 ปี",
            "chief_complaint": "เหนื่อยง่าย บวมเท้า",
            "history": {
                "present": ["หายใจลำบากเมื่อนอนราบ", "ขาบวม 2 ข้าง"],
                "past": ["เบาหวาน", "ความดัน"],
                "social": ["ไม่สูบบุหรี่"]
            },
            "tests": {
                "BNP": {"cost": 150, "result": "สูงมาก"},
                "Chest X-ray": {"cost": 200, "result": "หัวใจโต ปอดมีน้ำ"],
            },
            "answer": "ภาวะหัวใจล้มเหลว (Heart failure)"
        }
    ],
    "hard": [
        {
            "id": 5,
            "name": "ผู้ป่วยหญิง อายุ 28 ปี",
            "chief_complaint": "มีไข้เรื้อรัง 1 เดือน น้ำหนักลด",
            "history": {
                "present": ["ไอมีเสมหะปนเลือดเล็กน้อย", "เหงื่อออกกลางคืน"],
                "past": ["ไม่มีโรคประจำตัว"],
                "social": ["อาศัยอยู่กับผู้ป่วยวัณโรค"]
            },
            "tests": {
                "Chest X-ray": {"cost": 250, "result": "พบ cavitary lesion ที่ปอดขวาบน"},
                "Sputum AFB": {"cost": 200, "result": "AFB positive"},
            },
            "answer": "วัณโรคปอด (Pulmonary Tuberculosis)"
        },
        {
            "id": 6,
            "name": "ผู้ป่วยชาย อายุ 55 ปี",
            "chief_complaint": "อ่อนแรงครึ่งซีกซ้ายทันทีทันใด",
            "history": {
                "present": ["พูดไม่ชัด", "แขนขาซ้ายไม่มีแรงทันที"],
                "past": ["ความดันโลหิตสูง", "สูบบุหรี่"],
                "social": ["ดื่มสุราประจำ"]
            },
            "tests": {
                "CT Brain": {"cost": 500, "result": "พบ infarction ที่ MCA ขวา"},
            },
            "answer": "โรคหลอดเลือดสมองตีบ (Ischemic stroke)"
        }
    ]
}

# === ฟังก์ชันสุ่มเคส ===
def pick_case(level):
    return random.choice(CASES[level])

# === UI เริ่มต้น ===
st.title("🩺 เกมจำลองการวินิจฉัยทางการแพทย์")
st.write("**หมายเหตุ:** เกมนี้ใช้เพื่อการศึกษา ไม่ใช่คำแนะนำทางการแพทย์จริง")

level = st.radio("เลือกระดับความยาก:", ["easy", "medium", "hard"], horizontal=True)

if "case" not in st.session_state or st.button("สุ่มเคสใหม่"):
    st.session_state.case = pick_case(level)
    st.session_state.money = 0
    st.session_state.tests_done = []

case = st.session_state.case

st.subheader(f"👤 {case['name']}")
st.write(f"**อาการหลัก:** {case['chief_complaint']}")

with st.expander("ดูประวัติเพิ่มเติม"):
    st.write("**อาการปัจจุบัน:**")
    for h in case["history"]["present"]:
        st.write("- ", h)
    st.write("**โรคประจำตัว:**")
    for h in case["history"]["past"]:
        st.write("- ", h)
    st.write("**ประวัติทางสังคม:**")
    for h in case["history"]["social"]:
        st.write("- ", h)

st.markdown("---")

# === สั่งตรวจ ===
st.subheader("🔬 เลือกการตรวจ")
for test_name, info in case["tests"].items():
    if test_name not in st.session_state.tests_done:
        if st.button(f"สั่งตรวจ {test_name} ({info['cost']} บาท)"):
            st.session_state.tests_done.append(test_name)
            st.session_state.money += info["cost"]

if st.session_state.tests_done:
    st.write("**ผลตรวจที่คุณสั่ง:**")
    for t in st.session_state.tests_done:
        st.write(f"- {t}: {case['tests'][t]['result']}")
    st.write(f"💰 ค่าใช้จ่ายรวม: {st.session_state.money} บาท")

st.markdown("---")

# === การวินิจฉัย ===
diag = st.text_input("📝 ใส่การวินิจฉัยของคุณ:")

if st.button("ยืนยันการวินิจฉัย"):
    correct = case["answer"]
    st.write("### ✅ ผลลัพธ์")
    st.write(f"การวินิจฉัยของคุณ: {diag}")
    st.write(f"คำตอบที่ถูกต้อง: {correct}")
    if diag.strip().lower() == correct.strip().lower():
        st.success("ถูกต้อง! 🎉 การวินิจฉัยตรง")
    else:
        st.error("ยังไม่ถูกต้อง ลองสังเกตผลตรวจและอาการมากขึ้น")
    st.write(f"ค่าใช้จ่ายรวม: {st.session_state.money} บาท")
