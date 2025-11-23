**Server Sundaram**
A Food Order Tracking Chatbot using Dialogflow and Python

**Overview**
Server Sundaram is an intelligent chatbot designed to mimic restaurants and food delivery services manage and track customer orders seamlessly. Built using Dialogflow for natural language understanding and Python for backend integration, this chatbot provides order status updates, handles customer queries, and improves overall user experience.

**Features**
Order Placing : Customers can place new food orders based on the menu.
Order Tracking: Customers can check the status of their food orders.
Natural Language Interaction: Powered by Dialogflow for smooth conversational flow.
Multi-Platform Support: Can be integrated with websites, mobile apps, or messaging platforms.
Customizable Responses: Easily modify intents and responses for your brand tone.
Backend Integration: Python-based server connects to MyySQL database.


**Tech Stack**

Dialogflow: For NLP and intent management.
Python Streamlit : For Web UI and chatbot hooks.
Database: MySQL (Local) , FreeDB.


**Architecture**

1. User Interaction → Dialogflow Agent → Python backend Logic → Database → Response to User.
2. Dialogflow handles intents like:
  - Track Order
  - New Order
  - Cancel Order
3. Python backend processes requests and fetches data from the database.
