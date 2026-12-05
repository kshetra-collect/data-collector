# data-collector

Scheduled collection of public news for Kshetra's city coverage. Each run splits the city list
across parallel jobs; each job collects, translates (self-hosted LibreTranslate) and embeds the
stories, then writes them to a staging database over a private network.

The collector code runs from a private container image; this repository holds only the workflow.
Run logs show city names and counts only.
