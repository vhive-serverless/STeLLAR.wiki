## Deployment

1. In Azure Functions, functions have to be deployed in separate Function Apps for cold-start measurements to work. Hypothesis: this is because as soon as a function in a Function App is invoked, all functions in that Function App are brought back into memory.