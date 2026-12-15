# Daily Weather Update Automation Using Make.com

## Project Overview

<img width="1331" height="583" alt="Weather Update Scenerio Snapodshot" src="https://github.com/user-attachments/assets/f4f57ef9-7799-4bae-8201-e2d383327f35" />

This Daily Weather Update Automation is a workflow built with Make.com that retrieves current weather information using the OpenWeatherMap API and sends personalised weather notifications through Telegram.

The automation checks the temperature and uses conditional routing to determine which notification to send.

- When the temperature is below 20°C, Telegram sends a cold-weather notification with a reminder to dress warmly.
- When the temperature is 20°C or above, Telegram sends an alternative notification encouraging the recipient to prepare for the day.

The scenario is configured to run automatically every morning at 7:00 AM.

## Business Problem

Checking weather conditions manually every morning can become repetitive, especially when the information is needed before starting the day's activities.

This automation addresses that need by retrieving current weather information, evaluating the temperature and sending an appropriate notification through Telegram without requiring a manual check each morning.

## Project Objectives

- Automate the retrieval of current weather information.
- Connect an external weather service to Make.com using an API.
- Apply conditional logic based on temperature.
- Send different Telegram notifications depending on the weather condition.
- Schedule the workflow to run every morning at 7:00 AM.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Make.com | Workflow automation and conditional routing |
| OpenWeatherMap API | Retrieves current weather information |
| Telegram Bot | Delivers weather notifications |

## Workflow Architecture

The automation follows this structure:

```text
Scheduled Scenario (7:00 AM)
             |
             v
      OpenWeatherMap
      Get Current Weather
             |
             v
     Conditional Router
             |
       Temperature
        Evaluation
             |
       +-----+-----+
       |           |
       v           v
 Temperature    Else Route
 Below 20°C      (20°C or above)
       |           |
       v           v
 Telegram Bot  Telegram Bot
 Cold Weather  Alternative
 Notification  Weather Message
```

## Step-by-Step Implementation

### Step 1: Create an OpenWeatherMap Account and API Key

I used OpenWeatherMap as the external weather service for this automation.

The setup involved:

1. Creating an account on OpenWeatherMap.
2. Navigating to the API section.
3. Generating an API key.
4. Waiting for the API key to become active before proceeding with the integration.

The API key was used to connect OpenWeatherMap with Make.com.

### Step 2: Create a Scenario in Make.com

I created a new scenario in Make.com and named it:

**Daily Weather Update Automation**

This scenario serves as the main environment for building and managing the workflow.

### Step 3: Configure OpenWeatherMap

I added the OpenWeatherMap module to the scenario and selected the **Get Current Weather** action.

<img width="452" height="503" alt="OpenWeathereMap Module" src="https://github.com/user-attachments/assets/4df9fbea-7a13-4efe-ab94-ad16106a7513" />

This module connects to the external weather service and retrieves current weather information for use in the subsequent workflow steps.

### Step 4: Configure Conditional Routing

After retrieving the weather information, I added a conditional router to create two possible routes based on temperature.

The routing condition checks whether the temperature is below 20°C.

**Route 1: Temperature Below 20°C**

When the temperature is below 20°C, the workflow follows this route and sends a Telegram notification informing me that it is a chilly morning and reminding me to dress warmly.

**Route 2: Else Route**

When the first condition is not met, the workflow follows the alternative route.

This covers temperatures of 20°C or above. A different Telegram notification is sent, informing me that the weather is relatively warm and encouraging me to prepare for the day.

### Step 5: Configure Telegram Notifications

I added two Telegram Bot modules to the scenario, with one connected to each conditional route.

Each module sends a different message depending on the route taken.

**Cold Weather Notification**

The message includes:
- A morning greeting.
- A reminder to dress warmly when the temperature is below 20°C.
- Temperature and weather condition fields.
- A closing message wishing me a wonderful day.

**Alternative Weather Notification**

The message includes:
- A morning greeting.
- A message indicating that the weather is relatively warm.
- Temperature and weather condition information.
- A closing message wishing me a productive day.

### Step 6: Configure the Scenario Schedule

I configured the Make.com scenario to run automatically every day at **7:00 AM**.

This allows the workflow to retrieve the current weather information and send the appropriate Telegram notification each morning.

### Step 7: Test and Activate the Scenario

Before relying on the scheduled automation, I tested the workflow to check that the conditional routes and Telegram notifications worked as expected.

I tested both temperature conditions and confirmed that the appropriate Telegram message was generated for each route.

After testing, I activated the scenario.

## Testing and Validation

The workflow was tested using both conditional routes.

| Test Scenario | Expected Behaviour |
|---|---|
| Temperature below 20°C | Cold-weather notification sent through Telegram |
| Temperature of 20°C or above | Alternative weather notification sent through Telegram |

The Make.com execution history also shows successful scheduled executions on December 13, 14 and 15, 2026.

This confirms that the scheduled scenario was running successfully during those executions.

## Project Screenshots

The following screenshots can be added to document the implementation:

```text
screenshots/
├── make-workflow-overview.png
├── telegram-cold-weather.png
├── telegram-alternative-weather.png
└── make-execution-history.png
```

### Workflow Overview

Add a screenshot of the complete Make.com scenario showing the OpenWeatherMap module, conditional router and both Telegram Bot modules.

### Telegram Notifications

Add screenshots showing the notifications generated by the two conditional routes.

### Execution History

Add a screenshot showing the successful scheduled executions in Make.com.

## Key Concepts Learned

Working on this project provided practical experience with:

- Connecting external services to Make.com through APIs.
- Retrieving current weather information using OpenWeatherMap.
- Building conditional routes in Make.com.
- Integrating Telegram Bot for automated notifications.
- Configuring scheduled automation.
- Testing and validating automation workflows.

## Conclusion

The Daily Weather Update Automation demonstrates how Make.com can be used to connect an external weather service, apply conditional logic and deliver automated notifications through Telegram.

Rebuilding this workflow in Make.com after previously implementing it with Zapier also gave me an opportunity to explore a different automation platform and gain more practical experience with API integration.

The project reinforced the importance of understanding workflow logic, testing automation thoroughly and ensuring that each step performs as expected.
