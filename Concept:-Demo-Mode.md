# Overview
The idea here is to make use of the offline-first nature of the architecture for a few distinct but related purposes, list below. Demo Mode is part of the larger architectural concept around Onboarding for both [customers](Onboarding) and [contributors](8-Hour Contributor).

## Purpose 1: "Trialing" on HospitalRun
Traditional SAAS offering have infrastructure overhead to support trails of a system. However, the offline-first architecture allows us to offer a demo mode of the system that allows potential "customers" to test the functionality using only offline storage. 
## Purpose 2: Training on HospitalRun
Most enterprise data systems require the use of a separate "sandbox" instance where users can enter data into the system for the purposes of either learning, re-learning, or teaching a given feature or function. Again, the offline-first nature of the system gives us a way to support a "training mode" in production systems by use of the demo architecture.
## Purpose 3: Maintaining a "Release set" of Demo data
As code contributors on board with the system, the burden of demo data for the purposes of development and testing becomes more and more problematic. The demo mode includes a set(s) of development demo data, that not only is meant to help train users of the system but can help train developers who need to learn the business functions of the app.
# The Architecture