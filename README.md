# 🎮 Audit of Legends

<p align="center">
  <img src="Ressources/Audit_Of_Legends.png" alt="Audit of Legends">
</p>

<p align="center">
  <a href="Wiki.md"><img src="https://img.shields.io/badge/See%20the%20Wiki-brown" alt="Wiki"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="Install.md"><img src="https://img.shields.io/badge/See%20installation%20guide-brown" alt="Installation"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="Builds/"><img src="https://img.shields.io/badge/See%20installation%20files-brown" alt="Builds"></a>
</p>

---

## 🎯 The challenge: 76 hours to create a serious game

This project had a pretty crazy concept: create a **complete serious game about the profession of university auditor** in only **76 hours** (3 days). We not only had to learn about a profession we knew nothing about, but also design and develop a game capable of teaching something to players.

We developed the game on **Unity**, which allowed us to quickly implement the gameplay mechanics and the character interaction interface.

The game's objective is to help beginners in the audit field understand **what it's really like to conduct their first audit**. Not a boring theoretical course, but a real interactive experience that shows the concrete challenges of the profession.

⚠️ **Before playing**: we really recommend reading [**our wiki**](Wiki.md) to fully understand the context of the auditor profession. It will make the experience much more interesting!

<p align="center">
  <img src="Ressources/AuditOfLegendsPres.gif" alt="Gameplay">
</p>

---

## 🎓 What you learn by playing

The game focuses on three main educational objectives. We tried to make each one as concrete and immersive as possible.

### Understanding the complete audit process

An audit isn't just about asking questions and writing a report. It's a structured process in three main phases: **Preparation, Execution, and Communication**. And each phase matters.

In the game, you'll quickly realize that poor preparation makes the execution much less effective. You need to **learn to manage your time**: how much time to dedicate to each phase? What are the priorities? Can you skip preparation to go faster? (Spoiler: no.)

The idea is that after a few games, you'll understand how to balance these different phases and manage your resources intelligently. You'll also understand that these phases are **interdependent**: what you do (or don't do) in one phase has direct consequences on the following ones.

### The difficulty of gathering information

This is probably the most complex and interesting aspect of the auditor profession: **obtaining reliable information from employees**. And believe us, it's far from simple.

In the game, you'll interact with different employee profiles. Some are cooperative, others suspicious. Some willingly give you information, others hide it. And even when someone gives you information, there's no guarantee it's true or useful.

You'll have to manage several challenges:

**Dialogue isn't easy.** Some employees are reluctant to share sensitive information. They're sometimes afraid of consequences, or simply don't trust you. You need to learn to create a climate of trust.

**Information isn't always reliable.** You'll receive contradictory testimonies, biased information, sometimes even deliberate lies. It's up to you to sort truth from fiction.

**Not all information is useful.** Some will drown you in unimportant details. You need to know how to identify what really matters for your audit.

The game simulates these interactions with a **trust system**: the more an employee trusts you, the more they'll be inclined to give you quality information. But be careful, trust is earned... or lost.

### The real impact of an audit

An audit is useless if you just list problems without proposing solutions. This part of the game focuses on **writing the final report** and especially on **supporting the implementation of solutions**.

You'll understand that an audit is above all a **tool for continuous improvement**. Identifying flaws is good. Proposing concrete and realistic solutions is better. And supporting their implementation is ideal.

In the game, you'll have to write a report based on the information you've collected. The audit committee will then evaluate the quality of your work. Are your conclusions correct? Are your recommendations relevant? Are they applicable?

The objective is to make you understand that the audit is not an end in itself, but a means to help the organization progress.

---

## 🕹️ How to play

The game puts you in the shoes of an auditor who has just received a new assignment from management. Here's how it unfolds:

### Phase 1: The mission

You receive an email from management assigning you an audit topic. You're directly connected to the hierarchy, which gives you certain authority, but also responsibilities.

Once the topic is accepted, you spend about 2 months learning about the domain (in the game, we summarize the essential points you need to know to conduct your interviews effectively).

### Phase 2: The interactions

This is the heart of the game. You're free to meet the employees you want, when you want. Each employee has their personality, their level of knowledge about the subject, and their level of trust in you.

When you meet someone, you discuss with them. If they know relevant information AND they trust you enough, they'll share it with you. The higher the trust level, the more willing they'll be to help you. The higher their knowledge level, the more useful their information will be.

There are different employee profiles: some are naturally collaborative, others are suspicious or even hostile. **The order in which you meet them matters**. Talking with the right people first can open doors... or close them.

You can write your report whenever you want, but be careful: if you rush without enough reliable information, your report will be incomplete or inaccurate.

### Phase 3: The final report

When you feel you have enough information, you write your report. The audit committee will then evaluate it and give you feedback on the quality of your work.

Your score depends on the **accuracy of the information** you've collected and the **relevance of your conclusions**. If you believed lies or neglected important aspects, it will show in the evaluation.

---

## 🎮 Game features

⚠️ **Important note**: Not all features described below are necessarily implemented in the current prototype. The prototype is designed as a development base that you can improve or rebuild.

### What you can do

- Choose between different audit topics
- Interact with audited persons whenever you want
- Meet multiple people with different behaviors (collaborative, suspicious, hostile...)
- Decide the order of interactions yourself
- Produce a report based only on the information you've discovered

### Game logic

- Each interaction produces different reactions depending on the employee's profile
- Not all information is true (some employees lie or are mistaken)
- An information verification system is present
- You're limited in time/actions to simulate the time pressure of a real audit
- A trust system influences the audited persons' responses

### Interface

- A smooth interaction system with the audited persons
- A final display that evaluates the quality of your work
- A trust indicator for each audited person (more or less visible depending on your choices)

---

## 🛠️ Development constraints and freedom

The client gives you free rein on the technology used and on the aspects of the game you want to develop. Whether you prefer a 2D, 3D, text-based game or other, it's up to you to decide.

**The only real constraint**: the game must give a realistic overview of the profession to beginners. Not too simplified, otherwise it loses its educational value. That's why we took the time to properly document the profession in [the wiki](Wiki.md).

**An important recommendation**: it would be interesting to create randomly generated scenarios rather than a fixed scenario. That way, players can play multiple times on the same theme and really learn the mechanics, instead of just memorizing the "right answers" of a unique scenario.

---

## 📜 The team

This project was created in 76 hours by:
- Amine Belhaj
- Alexandre Couton
- Antoine Chaumet
- Auguste Dalaye

Project developed as part of a game jam on creating serious games, in April 2025.