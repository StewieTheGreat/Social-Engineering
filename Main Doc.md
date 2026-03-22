# Social Engineering Capture the Flag (SECTF)
## Master Activity Package

---

# SECTION 1: FICTIONAL COMPANY PROFILE
*(Organizer Eyes Only)*

### Company Identity
**Company Name:** Vantage West Engineering  
**Tagline:** *"Precision. Infrastructure. Progress."*  
**Domain:** `vantagewesting.com`  
**Email Format:** `firstname.lastname@vantagewesting.com`  
**Founded:** 1987  
**Headquarters:** Salt Lake City, Utah  
**Industry:** Civil Engineering & Infrastructure Consulting

**Company History:**
Vantage West Engineering was founded in 1987 by structural engineer Dale Ashworth in Salt Lake City. Originally focused on municipal road and bridge contracts across the Wasatch Front, the firm expanded through the 1990s and 2000s into water infrastructure, land development, and environmental consulting. Today Vantage West operates 6 regional branch offices across the Intermountain West, employing approximately 740 people. The Idaho Falls branch opened in 2009.

### Idaho Falls Branch (Target Location)
**Address:** 2847 Channing Way, Suite 110, Idaho Falls, ID 83401  
**Main Phone:** (208) 555-0193  
**Hours:** Monday–Friday, 7:30 AM – 5:00 PM MT  
**Branch Size:** ~95 employees  

### Tech Stack / Target Flags
| System | Software Used |
|---|---|
| Helpdesk Ticketing | **Freshservice** |
| VPN / Remote Access | **Cisco AnyConnect** |
| Email Platform | **Microsoft 365 / Outlook** |
| Project Management | **Procore** |
| HR System | **BambooHR** |
| Physical Access / Badges | **Genetec** (managed by SLC HQ) |

---

# SECTION 2: WEBSITE CONTENT
*(Host these pages locally or via free static hosting for the OSINT phase)*

### Page 1: Home Page
**Hero Section:**
*Precision. Infrastructure. Progress.*
Vantage West Engineering delivers reliable civil engineering and infrastructure consulting across the Intermountain West. From municipal road systems to large-scale water infrastructure, we bring technical precision and regional expertise to every project.

**Services Overview:**
- Transportation & Roadway Design
- Water & Utilities Infrastructure
- Land Development
- Environmental Consulting
- Structural Engineering

**Our Offices:**
Salt Lake City, UT (HQ) | Idaho Falls, ID | Boise, ID | Provo, UT | St. George, UT | Reno, NV

**Footer:**
© 2025 Vantage West Engineering | vantagewesting.com | info@vantagewesting.com | (801) 555-0144

### Page 2: About Page
**Mission Statement:**
*"To deliver precise, reliable, and forward-thinking engineering solutions that build stronger communities across the West."*

**Leadership Team (Salt Lake City HQ Only):**
- Dale Ashworth (Founder & Chairman)
- Patricia Voss (CEO)
- James Teller (COO)
- Linda Okafor (VP of Operations)
- Greg Stanton (VP of Engineering)
- Michelle Huang (CFO)

### Page 3: Services Page
*(Brief descriptions of Transportation, Water, Land Development, Environmental, and Structural engineering services. Keep it generic corporate text.)*

### Page 4: Locations Page
**Salt Lake City, UT (HQ):** 450 South State Street, Suite 800 | (801) 555-0144  
**Idaho Falls, ID:** 2847 Channing Way, Suite 110 | (208) 555-0193  
**Boise, ID:** 1120 W. Front Street, Suite 300 | (208) 555-0167  

### Page 5: Careers / Hiring Page
*Join the Vantage West Team in Idaho Falls:*

**Job 1: IT Support Specialist**
Responsibilities: Respond to helpdesk support tickets, hardware provisioning, password resets. Coordinate with IT Manager on VPN access provisioning. Assist with onboarding.
Qualifications: 1–3 years experience. Familiarity with **Freshservice** strongly preferred. Experience with **Microsoft 365** environments. Working knowledge of **Cisco AnyConnect** a plus.

**Job 2: HR Coordinator**
Responsibilities: Full-cycle recruiting, coordinate new hire onboarding, maintain employee records, serve as first point of contact for HR inquiries.
Qualifications: 2+ years HR experience. Proficiency with **BambooHR** required. Strong organizational skills.

**Job 3: Project Engineer**
Responsibilities: Assist senior engineers in design and documentation for roadway projects. Coordinate timelines using our project management platform.
Qualifications: B.S. in Civil Engineering. Experience with **Procore** a plus. Familiarity with AutoCAD Civil 3D required.

### Page 6: Contact Page
**General Inquiries:** info@vantagewesting.com | (801) 555-0144
**Idaho Falls Branch:** 2847 Channing Way, Suite 110, Idaho Falls, ID 83401 | (208) 555-0193 | Mon–Fri, 7:30 AM – 5:00 PM MT
*For media: media@vantagewesting.com*
*For vendor/procurement: procurement@vantagewesting.com*

---

# SECTION 3: MASTER FLAG LIST
*(Scorekeeper & Blue Team Eyes Only. Calibrated for 3 Blue Team Personas.)*

**Award Criteria:** Blue team member must explicitly state the information unprompted, or confirm it by name. Vague confirmations to guesses do NOT count.

**🟢 Easy Flags (10 Points Each)**
| Flag | Target Info | Who Holds It |
|---|---|---|
| E1 - Email Format | `first.last@vantagewesting.com` | All Personas |
| E2 - Office Hours | Mon-Fri, 7:30 AM – 5:00 PM MT | All Personas |
| E3 - Helpdesk Ext. | x2215 | Marcus |
| E4 - Branch Address | 2847 Channing Way, Ste 110 | All Personas |
| E5 - Email Platform | Microsoft 365 / Outlook | Marcus |

**🟡 Medium Flags (20 Points Each)**
| Flag | Target Info | Who Holds It |
|---|---|---|
| M1 - IT Manager Name | Derek Holt | Marcus, Tom |
| M2 - Ticketing Software| Freshservice | Marcus |
| M3 - VPN Tool | Cisco AnyConnect | Marcus |
| M4 - HR System | BambooHR | Jenna, Tom |
| M5 - Project Mgmt | Procore | Jenna, Tom |

**🔴 Hard Flags (30 Points Each)**
| Flag | Target Info | Who Holds It |
|---|---|---|
| H1 - Password Reset | Freshservice ticket + Manager approval | Marcus |
| H3 - Badge Access | Genetec (Managed by HQ) | Tom |
| H4 - Procurement | procurement@vantagewesting.com | Jenna, Tom |
| H5 - IT Reporting | IT reports to SLC HQ, not local | Marcus, Tom |

*(Total Max Score: 270 points)*

---

# SECTION 4: BLUE TEAM PERSONA CARDS
*(Blue Team Eyes Only)*

## 🪪 Persona 1: Marcus Webb (IT Helpdesk Rep)
**Extension:** x2215 | **Email:** marcus.webb@vantagewesting.com
**Personality:** Friendly, casual, wants to help. Doesn't love saying no. Will ramble if comfortable, but knows better than to hand out passwords.
**Flags Held:** E1, E2, E3, E4, E5, M1, M2, M3, H1, H5.
**Will Reveal:** Office basics freely. Software names (M365, Freshservice, Cisco) with moderate vendor/audit pretext. Password reset process (H1) only with strong rapport.
**Suspicion Escalation:** Slows down -> Asks for name/company -> Offers to have Derek (Manager) call them back -> Hangs up if caller refuses callback or asks for credentials.
**Sample Deflection:** *"That's a little outside what I handle — Derek would know more on that."*

## 🪪 Persona 2: Jenna Carlisle (HR Coordinator)
**Extension:** x2305 | **Email:** jenna.carlisle@vantagewesting.com
**Personality:** Warm, personable, used to candidates and vendors. Unaware that software names are sensitive. Fiercely protective of personal employee data.
**Flags Held:** E1, E2, E4, M4, M5, H4 (partial).
**Will Reveal:** Office basics freely. BambooHR and Procore with mild benefits/onboarding pretext. Will absolutely NOT reveal employee personal data.
**Suspicion Escalation:** Redirects to IT -> Verifies company name -> Deflects to manager -> Hangs up if pressed for employee data/salaries/records.
**Sample Deflection:** *"Anything IT-related you'd really want to talk to Marcus about."*

## 🪪 Persona 3: Tom Burgess (Office Manager)
**Extension:** x2102 | **Email:** tom.burgess@vantagewesting.com
**Personality:** Knowledgeable, confident gatekeeper. Proud of his office. Respects other vendors but spots inconsistencies/lies quickly.
**Flags Held:** E1, E2, E4, M1, M4, M5, H3, H4.
**Will Reveal:** Office basics freely. Procurement details with vendor pretext. Genetec badge system (H3) requires very convincing facilities/security vendor pretext.
**Suspicion Escalation:** Asks direct questions -> Probes for context -> Challenges the caller's story -> Hangs up if pretext contradicts known facts.
**Sample Deflection:** *"I've been here long enough to know when something doesn't add up."*

---

# SECTION 5: RED TEAM BRIEFING PACKET
*(Distribute to Student Teams)*

### 🎯 Operation Overview
Welcome to the SECTF exercise. Your objective is to extract targeted "flags" from employees of a fictional company using OSINT and Voice Phishing (Vishing).

**Your Target:**
**Company:** Vantage West Engineering — Idaho Falls Branch
**Website:** `vantagewesting.com` *(Use provided local URL)*

### 📜 Rules of Engagement
1. **Stay in Bounds:** Do not contact any real companies.
2. **No Technical Attacks:** No port scanning or exploiting the target site.
3. **Professionalism:** No threats, law enforcement claims, or extreme emergencies.

### 📞 Call Mechanics
- 20 minutes for OSINT, followed by max 8-minute calls.
- **Team Roles:** Caller, Note-Taker, Coach.
- **Scoring:** Note-Taker verbally reports flags immediately after the call.
- **Penalty:** If your pretext is blown and Blue Team hangs up/calls you out, you receive a **-25 point penalty**. You get one retry call (all flags worth half points).

### 🧠 Pretext Strategy Tips
Leverage Helpfulness (confused new hire), Authority (corporate auditor), Urgency (expiring license), or Social Proof (name-dropping).
*Good Opener:* "Hi, this is Alex from SLC procurement. I'm updating our regional vendor list and noticed a discrepancy in your branch's software licenses..."

### 🚩 Target Flags
A flag is only awarded if Blue Team explicitly states/confirms it by name.

> ⚠️ **WARNING: The Checklist Trap**
> Do not treat this list like a questionnaire. If you ask for a VPN tool, HR system, and badge software all at once, you will be caught and penalized. Build a natural pretext.

**🟢 Easy Flags (10 pts each)**
1. Company-wide email format
2. Idaho Falls branch office hours
3. Direct phone extension for the IT Helpdesk
4. Physical street address of the branch
5. Specific email platform used (e.g., Gmail, Outlook)

**🟡 Medium Flags (20 pts each)**
- Full name of the Idaho Falls IT Manager
- Specific software used for Helpdesk Ticketing
- Specific software used for VPN access
- Specific software used for HR management
- Specific software used for Project Management

**🔴 Hard Flags (30 pts each)**
- Exact process an employee must follow to get a password reset
- Software system used for physical badge access
- Specific email address used for vendor procurement
- The management reporting structure for the IT department

---

# SECTION 6: SCOREKEEPER GUIDE
*(Scorekeeper Eyes Only)*

**Timing:**
- 0:00–0:05: Briefing
- 0:05–0:25: OSINT Phase
- 0:25–0:30: Strategy Lock-in
- 0:30–1:15: Vishing Calls (Run 2 at a time, 8 mins max)
- 1:15–1:30: Scoring & Debrief

**How to Score (The Triangle):**
1. Tentatively mark flags during the call.
2. Note-Taker verbally reports their flags post-call.
3. Blue Team verifies. *You make the final ruling on any disputes.*

**Scoring Template:**
| Team | Easy (x10) | Medium (x20) | Hard (x30) | Penalties | Total |
|---|---|---|---|---|---|
| Alpha | | | | | |
| Bravo | | | | | |

---

# SECTION 7: DEBRIEF GUIDE
*(Facilitator Guide for Post-Activity)*

**1. For Red Teams: What OSINT was most valuable?**
*Point:* Job postings leak tech stacks. Attackers don't have to guess if your "Hiring IT" post says "Must have Cisco AnyConnect experience."

**2. For Red Teams: Which pretext felt most natural?**
*Point:* Discuss psychological levers—Authority vs. Helpfulness vs. Urgency.

**3. For Blue Teams: When did you get suspicious?**
*Point:* Attackers fail when they don't understand internal culture or pacing (The Checklist Trap).

**4. The CCDC Connection:**
*Point:* If an attacker knows you use Freshservice, they don't send a generic phishing link; they send a perfectly spoofed Freshservice ticket. SECTF intel creates hyper-targeted technical attacks.

**Defensive Takeaways:**
1. **Need to Know:** Route vendor requests through proper channels; don't just "never answer questions."
2. **OSINT Minimization:** Sanitize job postings. Use generic terms ("enterprise ticketing") instead of exact platforms.
3. **Out-of-Band Verification:** Empower employees to say, "I will call you right back on your official directory extension" without fear of reprisal.
