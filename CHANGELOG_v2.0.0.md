# Portfolio v2.0.0 - Comprehensive Update

## 🎯 Major Changes Overview

This update shifts the portfolio focus from **CyberSecurity** to **Network Engineering** as the primary specialization, with cybersecurity positioned as foundational knowledge.

---

## ✅ Completed Changes

### 1. **Default Language Changed to English**
- **File**: `script.js`
- **Change**: `let currentLanguage = localStorage.getItem('language') || 'en';`
- **Impact**: Website now loads in English by default instead of Indonesian

### 2. **Home Section - Hero & Cards**
- **Tagline Updated**:
  - EN: "Network Administrator Trainee | Networking & Basic Cybersecurity"
  - ID: "Network Administrator Trainee | Networking & Dasar Keamanan Siber"
- **Focus Card**:
  - EN: "Network Engineering" & "& Basic Cybersecurity"
  - ID: "Network Engineering" & "& Basic Cyber Security"
- **Modal Focus Content**: Updated to emphasize networking primary, cybersecurity basic

### 3. **About Section - Complete Restructure**

#### **Removed**:
- ❌ "Riwayat Keluarga" (Family Background) card

#### **Added**:
- ✅ **Professional Info** card (full-width):
  - **ID**: Info tentang jurusan SIJA, pengalaman konfigurasi Cisco/MikroTik/Linux, TryHackMe
  - **EN**: Information about SIJA major, Cisco/MikroTik/Linux configuration experience, TryHackMe

#### **Updated**:
- ✅ **Minat (Interests)** - Changed from 3 generic items to 3 networking-focused items:
  1. ID: "Mempelajari konfigurasi routing protocol (OSPF, EIGRP, BGP)"
     EN: "Learning routing protocol configuration (OSPF, EIGRP, BGP)"
  2. ID: "Membangun dan mengelola infrastruktur jaringan skala enterprise"
     EN: "Building and managing enterprise-scale network infrastructure"
  3. ID: "Mendalami network security dan best practices keamanan jaringan"
     EN: "Deepening network security and security best practices"

### 4. **Skills Section - Focus Description Updated**
- **New Focus**:
  - **ID**: "Saat ini fokus mengembangkan keahlian di bidang Network Engineering dengan pemahaman dasar Cyber Security sebagai fondasi pengetahuan keamanan jaringan"
  - **EN**: "Currently specializing in developing expertise in Network Engineering with basic Cyber Security fundamentals as a foundation for network security knowledge"

### 5. **Portfolio Section - Complete Rewrite with Role/Tools/Result Format**

All 3 projects now follow this structure:
- **Role**: Position/responsibility in the project
- **Tools**: Technologies/software used
- **Result**: Description of outcomes and documentation

#### **Project 1: Website Kelompok (Game Journal)**
- **Role**: UI/UX Designer & Front-End Developer
- **Tools**: HTML, CSS, JavaScript, AI Tools
- **Result**: Team project creating game journal/review website with modern responsive design

#### **Project 2: Cisco Learning**
- **Role**: Network Engineer Trainee
- **Tools**: Cisco Packet Tracer, OSPF, VLAN, ACL
- **Result**: Collection of practicum files, network topology simulations, complete documentation of routing protocols (OSPF, EIGRP), VLAN configuration, ACL, and network troubleshooting

#### **Project 3: Networking Learning**
- **Role**: Junior Network Administrator
- **Tools**: MikroTik, Debian Linux, CLI Terminal
- **Result**: Collection of practicum documents on network infrastructure configuration (MikroTik DHCP/NAT/Routing, Access Point WISP mode, Linux/Debian administration), systematic learning notes on IP addressing, subnetting, and network troubleshooting

---

## 📁 Files Modified

### 1. **script.js**
- Changed default language from 'id' to 'en'

### 2. **index.html**
- Replaced Family Background card with Professional Info card in About section
- Updated Interests items with 3 networking-focused items
- Changed all portfolio cards from single description to Role/Tools/Result structure
- Added `portfolio-details` class with proper data-i18n attributes

### 3. **translations.js**
- Updated `home.hero.tagline` (EN & ID)
- Updated `home.card.focus` (EN & ID)
- Updated `modal.focus` content (EN & ID)
- Replaced `about.family` with `about.professional` (EN & ID)
- Updated `about.interest` from 3 generic items to 3 networking-focused items (EN & ID)
- Updated `skills.info.focus_desc` (EN & ID)
- Completely rewrote all 3 portfolio projects with role/tools/result structure (EN & ID)

### 4. **styles.css**
- Added `.portfolio-details` styling for new portfolio structure
- Added proper spacing and typography for Role/Tools/Result format

---

## 🎨 Visual Changes

### Before:
- Portfolio cards had single description paragraph
- About section had Family Background card
- Interests were generic (cyber security, networking, coding)
- Focus: "CyberSecurity & Networking" (equal emphasis)

### After:
- Portfolio cards have structured Role/Tools/Result format
- About section has Professional Info card
- Interests are networking-focused (routing protocols, enterprise infrastructure, network security)
- Focus: "Network Engineering & Basic Cybersecurity" (networking primary)

---

## 🔍 Data-i18n Key Structure

### New Translation Keys Added:
```
about.professional.title
about.professional.text

about.interest.item1
about.interest.item2
about.interest.item3

portfolio.project.website.role
portfolio.project.website.role_text
portfolio.project.website.tools
portfolio.project.website.tools_text
portfolio.project.website.result
portfolio.project.website.result_text

portfolio.project.cisco.role
portfolio.project.cisco.role_text
portfolio.project.cisco.tools
portfolio.project.cisco.tools_text
portfolio.project.cisco.result
portfolio.project.cisco.result_text

portfolio.project.networking.role
portfolio.project.networking.role_text
portfolio.project.networking.tools
portfolio.project.networking.tools_text
portfolio.project.networking.result
portfolio.project.networking.result_text
```

### Removed Translation Keys:
```
about.family.title
about.family.child
about.family.father
about.family.father_job
about.family.mother
about.family.mother_job

about.interest.cyber
about.interest.network
about.interest.coding

portfolio.project.website.desc
portfolio.project.cisco.desc
portfolio.project.networking.desc
```

---

## 🧪 Testing Checklist

- [x] Default language loads as English
- [x] Language switcher works (EN ↔ ID)
- [x] Home tagline displays correctly
- [x] Focus card shows "Network Engineering & Basic Cybersecurity"
- [x] Modal Focus content updated
- [x] About section shows Professional Info instead of Family
- [x] About section shows 3 new networking-focused interests
- [x] Skills focus description updated
- [x] All 3 portfolio projects show Role/Tools/Result format
- [x] No data-i18n errors in console
- [x] All text translates correctly between EN and ID

---

## 📊 Content Strategy Shift

### Previous Focus:
- **Primary**: CyberSecurity
- **Secondary**: Networking
- **Position**: "CyberSecurity & Networking Student"

### New Focus:
- **Primary**: Network Engineering
- **Secondary**: Basic Cybersecurity (foundational)
- **Position**: "Network Administrator Trainee"

### Justification:
This aligns with:
1. Actual hands-on experience (Cisco, MikroTik, Linux/Debian)
2. SIJA major focus (Networking & Infrastructure)
3. Career path preparation (Network Engineering roles)
4. Realistic skill level (basic cybersecurity through TryHackMe)

---

**Version**: 2.0.0  
**Date**: 2026-10-05  
**Author**: Muhammad Galih Seto  
**Status**: ✅ Complete
