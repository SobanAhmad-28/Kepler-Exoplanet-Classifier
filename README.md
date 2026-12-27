# Kepler Exoplanet Classifier

NASA Kepler telescope ke signals se ye pehchanna ki signal asli planet hai
ya false positive.

## Project kya hai

Kepler telescope ne hazaaron stars ke saamne signals dekhe. Har signal ke
liye NASA ne baad me check karke bataya:

- **CONFIRMED** - asli planet confirm ho gaya
- **FALSE POSITIVE** - signal planet nahi tha
- **CANDIDATE** - abhi jawab nahi aaya

Is project me hum CONFIRMED aur FALSE POSITIVE signals par model train
karenge, phir CANDIDATE signals ko planet hone ki probability ke hisaab se
rank karenge.

## Data

- Source: NASA Exoplanet Archive, Kepler Objects of Interest (KOI) table
- 9,564 signals, 153 columns
- Download notebook ke andar link se hota hai, account nahi chahiye
- Data public hai, research aur education ke liye free hai (DOI: 10.26133/NEA4)

## Abhi kahan tak hua hai

**Day 1 - Data understanding** (`notebooks/01_data_understanding.ipynb`)

- Data import kiya NASA ke link se
- Shape dekha: 9,564 rows, 153 columns
- Target count: FALSE POSITIVE 4,839 | CONFIRMED 2,748 | CANDIDATE 1,977
- Missing values check kiye
- Kuch important columns aur graphs dekhe

Abhi koi model nahi bana hai, isliye koi result ya metric claim nahi hai.

## Aage ka plan

1. Leakage wale columns pehchanna aur hatana
2. Baseline, phir Logistic Regression aur Random Forest
3. PyTorch MLP khud likh kar compare karna
4. Error analysis aur CANDIDATE ranking
5. Streamlit demo

## Kaise chalaye

Notebook kholo aur cells ek-ek karke chalao. Data link se khud download
ho jayega.

Libraries: pandas, matplotlib, seaborn
