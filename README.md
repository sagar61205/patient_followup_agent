<h2>Patient Follow-Up Agent</h2>

An agentic AI system for automated patient follow-up management, built using LangChain 1.x (create_agent) with LangGraph orchestration and Claude Haiku as the reasoning LLM.

<h3>Architecture</h3>

ReAct pattern (reason → act → observe → repeat)
4 custom tools: load_patient, assess_clinical_risk, generate_care_plan, get_missed_appointments
Clinical risk thresholds: BNP, HbA1c, eGFR, BP, PHQ-9
Exposed via FastAPI REST endpoints

<h3>Results</h3>

100% tool call sequence accuracy across test scenarios
100% task completion rate
Identified 15 missed appointments and 8 high-risk heart failure patients from 100-patient synthetic dataset

<h3>Tech Stack</h3>
LangChain 1.x · LangGraph · Claude Haiku (Anthropic API) · FastAPI · Python

<h3>Note</h3>
Built independently to deepen hands-on agentic AI expertise. Uses synthetic patient data only. No real patient data involved.
