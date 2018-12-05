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

