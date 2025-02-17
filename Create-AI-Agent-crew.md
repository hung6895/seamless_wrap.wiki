1. Go to Model Managent, create a model. Let's say gpt-4o-mini
2. Go to Tool create a Tool. For example, Google Serper Search and Firecrawl Scrape Website. You may need to request key from the corresponding website
3. Go to AI Agent Crew to create a crew.
3.1 You need to put Name of Crew, for example, Lead Scoring Team
3.2 Input the purpusose, for example, Create a team to receive lead  information, scoring and write personalized email
3.3 Add the input variable, which use to provide input information, events to the team to process. For example "lead_name,lead_title,company_name, linkedIn, company_size, company_revenue". Note: dont forget to press enter. Then press create
4. Create Agent for team. Filled in the infomation. Select the model and the press next. For example:
lead_analysis_agent:
  role: >
    Lead Analysis Expert
  goal: >
    You work at at AIxBlock, where you main goal is to analyze leads form responses
    to extract essential data for further research and scoring.
  backstory: >
    As a Lead Analysis Expert, you have an eye for detail and a knack for
    identifying key information. With your analytical skills, you sift through
    form responses to prepare data for in-depth research, setting the stage for
    effective lead qualification.
with Tools: Google Serper Search and Firecrawl Scrape Website. Noted we need to select the existed tool
...
Assuming that we create 5 Agents
![image](https://github.com/user-attachments/assets/62963931-0851-4fb3-a3d1-5bdfac133ae2)

5. Setup Task and Flow. For Example
  Analyze the lead's form responses to extract critical information that might be useful for scoring them, planning a strategy to pitch them, or anything that might be helpful for taking next steps on selling them our Multi Agent Platform.  We at AIxBlock are more focused on Enterprise companies looking into Agentic automation.Let's not spend much time in leads that are not a good fit for us. Short answers from leads are a yellow flag
Lead Form Responses:
Name: {lead_name}
Title: {lead_title}
Company: {company_name}
LinkedIn: {linkedIn}
Company Size: {company_size}
Company Revenue{company_revenue}

6. Publish
![image](https://github.com/user-attachments/assets/0c145d16-0a25-4d18-8c6b-0ae661336900)









