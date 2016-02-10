# Background
In an ideal scenario, everyone, everywhere would use both agree on and use a common diagnostic coding scheme. For CURE International, a network of hospitals that's just getting underway with network-type activity, that's probably going to happen. For HospitalRun as a product overall, more flexibility is needed. 

At the beginning of the project, and as you can read [here](https://github.com/HospitalRun/hospitalrun-frontend/issues/36), we settled in on ICD-10 and built a pretty awesome typeahead search meant to solve the issue of combing through the 10,000+ diagnostic codes in ICD-10.

That had a few problems:
1. There are (of course) multiple flavors of ICD-10 as well as a [good deal of lague](https://www.webpt.com/blog/post/icd-9-vs-icd-10-what%E2%80%99s-difference) regarding a move to ICD-10, and the system needs to accommodate for that.
2. Even the type-ahead search was insufficient to support our usability requirements for clinicians. This shouldn't be surprising, as few people could or should have command of a coding structure with 10's of thousands of entries.

## On the Ground Realities with Medical Coding
There are several different ways that systems have/do try to manage the unwieldy nature of coding standards, from multi-click screens to having system admins pre-select codes. For individual clinicians (even if their facility treats a massive spectrum of issues), the reality is that each tends to see and treat a somewhat limited pathology. 

So for a healthcare facility, an ideal scenario would be the ability to both select and eventually migrate/re-code a diagnosis automatically through an administrative set. 

It would also be advantageous for a system to suggest (and allow the explicit editing of) a set of "standard" diagnostic codes while still providing access to an entire coding standard.

For clinicians, a system would ideally remember and prioritize the most common diagnostic codes that they tend to select first, followed by any facility standards, and finishing with the ability to search through the entire coding standard. 

Thus the following requirements (likely broken up into several feature tickets).

# An outside service on hospitalrun.io that allows new HospitalRun installations to download their preferred diagnostic coding standard
The idea here would be an screen under administration where the available diagnostic coding 
