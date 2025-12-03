# Online Learning LLM Analysis

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A research project using Large Language Models (LLMs) to analyze student evaluation comments for instructor teaching during online learning transitions.

## 📋 Project Overview

This project investigates gender and racial biases in student evaluations of teaching (SET) using LLM-based text analysis. We analyze **342,206 student comments** across four demographic groups:
- White-Male
- Non-White-Male  
- White-Female
- Non-White-Female

## 🎯 Research Objectives

### 1. Warmth Analysis (SMTH Hypothesis)
**Goal**: Test the Subordinate Male Target Hypothesis by examining if female instructors receive more warmth-related comments.

- **Coding**: Binary classification (warmth = 1/0)
- **Criteria**: Interpersonal warmth, caring/empathy, sincerity/trustworthiness, positive communication
- **Data**: Stratified random sample from `data_LLM`

### 2. Teaching Ability Analysis
**Goal**: Examine whether teaching quality (clarity, communication, course structure) changed pre/post lockdown event.

- **Coding**: 
  - Clarity (1/0)
  - Communication ability (1/0)
  - Course structure (lecture/interaction/none)
- **Data**: Aggregated by instructor (`tid`) × lockdown period (45,296 observations)

### 3. Free-Style Keyword Analysis
**Goal**: Identify most frequent emotionally charged keywords for each demographic subgroup.

- **Output**: 2×2 grid visualization (pre/post × demographic groups)
- **Data**: Aggregated by `yearmonth` × `gendernum` × `twhite`

### 4. Language Barrier Analysis
**Goal**: Analyze distribution of language barrier mentions across demographic groups.

- **Coding**: Binary classification (language_barrier = 1/0)
- **Output**: Used for subsequent econometric analysis
- **Data**: Stratified random sample from `data_LLM`

## 📊 Data Description

| Variable | Description |
|----------|-------------|
| `tid` | Instructor ID |
| `rcomments` | Raw student comments |
| `lockdown` | Pre/post event indicator (0/1) |
| `gendernum` | Instructor gender (0=Female, 1=Male) |
| `twhite` | Instructor race (0=Non-White, 1=White) |
| `yearmonth` | Time period |

## 🚀 Quick Start

### Installation

```bash
git clone https://github.com/walt1350969828-max/Online-learning-LLM.git
cd Online-learning-LLM
pip install -r requirements.txt# Online-learning-LLM-
his project investigates gender and racial biases in student evaluations of teaching (SET) using LLM-based text analysis. We analyze **342,206 student comments** across four demographic groups
