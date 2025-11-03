# AF Queue Monitor - Chrome Extension

> 🎯 **Se exakt väntetid i minuter istället för bara "lång kötid"**

Chrome-tillägg som visar exakta kötider på Arbetsförmedlingens kontaktsida. Ingen mer gissning - se precis hur länge du behöver vänta!

![Version](https://img.shields.io/badge/Version-0.5.0-blue?style=for-the-badge)
![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-4285F4?style=for-the-badge&logo=google-chrome&logoColor=white)

## ✨ Funktioner

### 🎯 **Exakta kötider**
- Visar precis hur många minuter du behöver vänta
- Ingen mer "lång kötid" - se exakt tid som 154.2 minuter

### 🔴🟡🟢 **Färgkodad status**
- **Grön**: Mycket kort kö (≤5 min)
- **Gul**: Kort kö (≤15 min)  
- **Orange**: Medellång kö (≤30 min)
- **Röd**: Lång kö (>30 min)

### 📱 **Flytande indikator**
- Diskret indikator i hörnet av sidan
- Klicka för detaljerad information
- Visar exakt kötid istället för vag information

## 🚀 Installation

### Manuell installation
1. Ladda ner alla filer från detta repository
2. Öppna Chrome och gå till `chrome://extensions/`
3. Aktivera "Utvecklarläge" (toggle i övre högra hörnet)
4. Klicka "Läs in uppackad"
5. Välj mappen med tillägget
6. Besök [Arbetsförmedlingens kontaktsida](https://arbetsformedlingen.se/kontakt/for-arbetssokande)

## 🎬 Hur det fungerar

1. **Besök kontaktsidan** - Gå till Arbetsförmedlingens kontaktsida som vanligt
2. **Se exakta tider** - Istället för "lång kötid" ser du: **"Just nu är det 154.2 min kötid"**
3. **Flytande indikator** - En diskret indikator visas med färgkodad status
4. **Klicka för detaljer** - Klicka på indikatorn för mer information

## 🔒 Integritet

Detta tillägg:
- ✅ **Samlar INGEN data** om dig eller din användning
- ✅ **Skickar INGET** till externa servrar  
- ✅ **Fungerar offline** när sidan är laddad
- ✅ **Läser endast** offentligt tillgänglig kötid-data
- ✅ **Ändrar INTE** någon annan funktionalitet på sidan

## 📋 Teknisk information

- **Manifest V3** - Senaste Chrome extension standarden
- **Minimala behörigheter** - Endast tillgång till arbetsformedlingen.se
- **Ingen bakgrundskörning** - Fungerar endast när du besöker sidan
- **Säker** - Inga externa API-anrop eller datainsamling

## ⚠️ Disclaimer

Detta tillägg är **inte officiellt** från Arbetsförmedlingen. Det visar endast offentligt tillgänglig data på ett mer användarvänligt sätt.

---

**Version 0.5.0 - Pre-publication Release**

*Gjort med ❤️ för alla som är trötta på att bara se "lång kötid"*