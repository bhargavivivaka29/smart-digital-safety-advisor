# 🛡️ Smart Digital Safety Advisor

A rule-based web application designed to help users identify common digital safety risks in suspicious messages and links before clicking, replying, or sharing sensitive information.

## 🌐 Live Demo

[Open Smart Digital Safety Advisor](https://bhargavivivaka29.github.io/smart-digital-safety-advisor/)

## 📌 Project Overview

Online scams and suspicious messages often use urgency, unknown senders, misleading offers, and requests for sensitive information.

Smart Digital Safety Advisor analyzes common warning signs using keyword-based checks and user-selected security factors. It generates a risk score and provides safety recommendations to encourage safer digital habits.

## ✨ Key Features

- **Message Analysis:** Enter a message or suspicious text for analysis.
- **Unknown Sender Detection:** Identify messages from unfamiliar senders.
- **Urgency Detection:** Check for pressure or fear-based messaging.
- **Suspicious Link Assessment:** Evaluate potential link-related warning signs.
- **Sensitive Information Detection:** Identify OTP and password requests.
- **Unrealistic Offer Detection:** Flag suspicious prizes and offers.
- **Risk Score:** Generate a score out of 100.
- **Risk Breakdown:** Display individual risk-factor scores.
- **Safety Recommendations:** Provide guidance based on the assessment.
- **Reset Assessment:** Clear the previous assessment and start again.

## ⚙️ Risk Assessment Model

The application evaluates five risk factors:

| Risk Factor | Maximum Weight |
|---|---:|
| Unknown Sender | 15 |
| Urgent Message | 15 |
| Suspicious Link | 25 |
| OTP / Password Request | 30 |
| Unrealistic Offer | 15 |
| **Total** | **100** |

The assessment combines message-based checks and user-selected security responses.

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- Git and GitHub
- GitHub Pages

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/bhargavivivaka29/smart-digital-safety-advisor.git
```

### 2. Open the project folder

```bash
cd smart-digital-safety-advisor
```

### 3. Run the application

Open `index.html` in your web browser.

No additional installation is required for the static web application.

## 🧪 Testing

The following basic functionality checks were performed:

- Message analysis and risk score generation.
- Security question selection.
- Risk score updates after selecting responses.
- Risk breakdown display.
- New assessment reset.
- Resetting all security responses to No.
- Resetting the risk score to zero.

## 🔒 Limitations

- This application uses rule-based checks and is not an AI-powered threat detection system.
- It cannot guarantee that a message or website is safe.
- Some sophisticated scams may not be detected.
- Users should independently verify suspicious messages through official sources.
- The risk score is an awareness indicator, not a formal security certification.

## 🎯 Project Objectives

- Promote digital safety awareness.
- Help users recognize common online scam indicators.
- Encourage careful handling of suspicious messages.
- Demonstrate practical implementation of rule-based risk assessment.

## 🔮 Future Enhancements

- Expand suspicious keyword detection.
- Improve URL pattern analysis.
- Add more test cases and automated testing.
- Improve accessibility and responsive design.
- Add multilingual safety recommendations.

## 👩‍💻 Author

**Bhargavi Vivaka**

B.Tech – Computer Science and Engineering (Data Science)

- GitHub: [bhargavivivaka29](https://github.com/bhargavivivaka29)
- LinkedIn: [LinkedIn Profile](https://www.linkedin.com/in/bhargavivivaka29/)

---

*Stay Safe • Stay Alert • Think Before You Click*
