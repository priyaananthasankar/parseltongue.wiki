# Python on Azure Functions
## Status: Public Preview
* Azure Functions V2 with Python is currently in public preview with Linux Consumption Plan.
* Currently cold start is 10-12 secs. Improvements are planned.
* Exploring Functions on AKS to use GPU's https://medium.com/@asavaritayal/azure-functions-on-kubernetes-75486225dac0 

# Try it out!
* https://aka.ms/functions-python-preview 
* https://aka.ms/functions-consumptionlinux-preview 

# Machine Learning with Functions

## Sample 1 : Topic Modeling using Gensim

This sample demonstrates LDA topic modeling of Gutenberg books using Gensim/NLTK/Azure Python Storage SDK/ PyLDAVis Python libraries.

Try it out!

curl -X POST -H 'Content-Type:application/json' -d '{ "container_name" : "janeausten", "num_topics" : 20 }' https://gutenbergery.azurewebsites.net/api/TrainBookcode=mhu/Ihigx/0wgEtuyRybGDXRSah0vJ3wdsGT7rd2MMuuZOMCPFauqw==https://gutenbergbooks.blob.core.windows.net/janeaustenmodels/ldamodel.html

Performs the following tasks:

* On HttpTrigger, loads dataset from blob, cleans dataset (removes newlines and carriage returns etc)
* Sentence tokenizes it and removes stopwords (NLTK)
* Builds a dictionary using this data and feeds it to Gensim for topic modeling
* Runs 15 passes of modeling , num_topics we need is 20 (this is just a human readable number)
* Uses the model, dictionary, corpus and visualizes topics using PyLDAVis
* Supposed to lemmatize the words (see Gaps/Issues below)
* Outputs the visualized HTML (PyLDAVIS)