# Short Name
Real-time Payments with Watson Assistant

# Short Description
Create a chatbot assistant to process payments and provide account information using Watson and Real-time Payments services on IBM Cloud


# Offering Type
Emerging Technologies


# Description

Chabots are radically transforming user experience for many of the services we need. This is allowing complex tasks to be done by just telling a bot to perform it for us. This code pattern demonstrates how the task of sending money can be performed by a bot, by just 'saying the word'.


# Author
* [Denzil Menezes](http://linkedin.com/in/denzil-menezes-a4277729)
* [Raheel Zubairy](https://www.linkedin.com/in/raheel-zubairy-36614416/)


# Code
* https://github.com/IBM/real-time-payments-chatbot

# Video
* https://youtu.be/lZTB39gKhVk

# Try the App
* http://real-time-payments-chatbot.mybluemix.net/


# Overview
In this code pattern, we will use IBM Cloud services to create a Node.js web application featuring a chatbot to send payments and provide account information. The Real-Time Payments service is used to manage user accounts and recipients, and to initiate payments. The Watson Assistant service will be used to create a dialog for the chatbot, which will process user's requests. The Natural Language Understanding service will enhance the chatbot capabilities to identify entities.

When the reader has completed this pattern, they will understand how to:
  * Create a chatbot dialog with Watson Assistant and Natural Language Understanding
  * Setup Real-Time Payments service to manage user's accounts and recipients, and process payments
  * Integrate chatbot with Real-Time Payments service to process payments and provide user information


# Architecture

(In Readme)

# Flow

1. The user accesses the chatbot through the real-time payments web application
2. Watson Assistant takes in natural language input and breaks and maps it to intents and entities that it has been trained for
3. User input is processed with Natural Language Understanding. The context is enriched with detected entities and keywords
4. Real-Time Payments processes the user's request such as sending payments, providing account data, or information on transactions
5. Watson Assistant uses the data/response from the Real-Time Payments service to provide an informative response
6. The response is delivered to the user through the chatbot in the web application


# Included components
* [Real-Time Payment](https://console.ng.bluemix.net/catalog/services/real-time-payments-service)
* [IBM Watson Assistant](https://www.ibm.com/watson/developercloud/conversation.html)
* [IBM Watson Natural Language Understanding](https://www.ibm.com/watson/developercloud/natural-language-understanding.html)



# Featured technologies
* Node js

# Blog(s)

Intelligent assistant sends money for you

-by Raheel Zubairy

As AI continues it evolution, the future of user experience is being revolutionized by smart chatbots.  These chatbots are now able to perform complex tasks and provide essential information through a quick chat. Developers can create these smart bots using Watson Assistant with Natural Language Understanding to provide a meaningful dialog.  In addition, developers can integrate chatbot with other services to complete complex tasks when prompted.  Thus providing a complete user experience.

These smart bots can be adopted by developers in banking institutions to perform essential services such as transferring money for a user to a recipient.  The Real-Time Payments on IBM Cloud makes this possible without the use of a wire transfer or a  third party.  As soon as the user tells the bot to send money, the bot is able to send money and update balances in both accounts instantaneously.

In this code pattern, we create a chatbot as part of a user banking experience. Once the user prompts the bot to send money to the recipient, the bot will perform the transfer and inform when the transfer is complete. In addition, the chatbot can provide account and transactions information when prompted.  This bot is made possible through Watson Assistant which takes in natural language input and provides a meaningful dialog.  This is done by classifying the intents and entities in the input and providing a response for it that it has been trained for. The Natural Language Understanding service enriches the context by reading in specific terms such as a user contact mentioned in the conversation.

Once the data is collected and interpreted by the bot, the real-time payments service can perform the task of sending money or providing bank account information. The Real-Time Payments service allows user to create a token for their bank account and add recipients through their tokens. Here a token could be a user's phone number or email.  Once a recipient is added by the user, they can transfer money in a secure way, without any third party, directly to the contacts account. The Real-Time Payments service leverages IBM Financial Transaction Manager, trusted by the world's largest financial institutions to meet their payment processing needs. As this pattern demonstrates that once the Real-Time Payments is integrated with a chatbot the process becomes fantastically straightforward.


# Related Links
* https://www.ibm.com/watson/services/natural-language-understanding/
* https://www.ibm.com/watson/ai-assistant/
* https://console.bluemix.net/docs/services/real-time-payments/index.html#getting_started_real_time_payments_short
* https://developer.ibm.com/code/patterns/create-a-real-time-payments-app/
* https://developer.ibm.com/code/patterns/create-cognitive-banking-chatbot/

