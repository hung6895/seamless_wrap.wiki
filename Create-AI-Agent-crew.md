**AIxBlock: Step-by-Step Guide to Setting Up a Lead Scoring Team**

### 1. **Create a Model**
- Go to **Model Management** and click **Create a Model**.
- Enter a name for the model. For example, `gpt-4o-mini`.

---

### 2. **Create Tools**
- Navigate to **Tools** and select **Create a Tool**.
- Add tools like **Google Serper Search** and **Firecrawl Scrape Website**.
- Note: You may need to request API keys from the corresponding services.

---

### 3. **Create an AI Agent Crew**
- Go to **AI Agent Crew** and click **Create a Crew**.
- Fill in the following information:

**3.1 Crew Name**
- Example: `Lead Scoring Team`

**3.2 Purpose**
- Example: `Create a team to receive lead information, score the leads, and write personalized emails.`

**3.3 Input Variables**
- Add the variables that the crew will use as inputs to process events. For example:
  - `lead_name`
  - `lead_title`
  - `company_name`
  - `linkedIn`
  - `company_size`
  - `company_revenue`
- **Important:** Press **Enter** after each variable. Then click **Create**.

---

### 4. **Create Agents for the Crew**
- Within the Crew setup, go to **Agents** and click **Create an Agent**.
- Fill in the agent information and assign a model:

**Example Agent:**
```
Name: lead_analysis_agent
Role: Lead Analysis Expert
Goal: Analyze lead form responses to extract essential data for further research and scoring.
Backstory: As a Lead Analysis Expert at AIxBlock, you have an eye for detail and excel at identifying key information from form responses. Your insights help optimize lead qualification.
Tools: Google Serper Search, Firecrawl Scrape Website (select from existing tools)
```
- Click **Next** to finalize the agent.
- **Tip:** Repeat this process to create up to 5 agents as needed.
![image](https://github.com/user-attachments/assets/62963931-0851-4fb3-a3d1-5bdfac133ae2)
---

### 5. **Set Up Tasks and Workflow**
- Go to the **Task & Flow** section and set up tasks.
- Define the workflow logic for the team.

**Example Task:**
```
Task Description: Analyze the lead's form responses to extract critical information useful for scoring, strategizing, and pitching AIxBlock's Multi-Agent Platform. Focus on enterprise companies interested in agentic automation. Leads with short responses should be flagged as potentially lower quality.

Lead Form Responses:
Name: {lead_name}
Title: {lead_title}
Company: {company_name}
LinkedIn: {linkedIn}
Company Size: {company_size}
Company Revenue: {company_revenue}
```
- **Note:** Don't forget to configure the output for the final task.
![image](https://github.com/user-attachments/assets/0c145d16-0a25-4d18-8c6b-0ae661336900)

---

### 6. **Publish the Crew**
- After verifying the setup, click **Publish** to activate the Lead Scoring Team.

Your AIxBlock crew is now live and ready to analyze leads, score them effectively, and personalize email communications for optimal engagement.
