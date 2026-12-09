# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| _North-star_ | | _____ | _____ |
| _Leading indicator_ | | _____ | _____ |
| _Guardrail_ | | _____ | _____ |


# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Drivers navigating familiar and unfamiliar routes.
- **Goal , what this user is ultimately trying to achieve:** Speed and simplicity for experienced drivers; guidance and discoverability for new drivers.
- **Friction / moment of misery , the specific pain blocking their goal:** Due to its complexity, users are bypassing Velocity and relying on manual workarounds to complete their day-to-day tasks, resulting in reduced operational efficiency. This declining adoption also limits our ability to gather meaningful feedback from real-world usage, creating a vicious cycle where product improvements become less informed and existing challenges worsen over time.
- **Current workaround , the external tool or manual process they rely on (M2):** Drivers bypass Velocity by communicating delivery updates directly to dispatchers, relying on paper manifests and screenshots, retrieving missing route information through phone calls, and overriding routing recommendations using their local knowledge.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** Velocity’s growing complexity makes it difficult for most users to perform simple day-to-day tasks efficiently.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** Simplify RouteLogic for everyday operations while preserving its specialized enterprise capabilities, maintaining its strength as a comprehensive solution for complex business needs.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Yes, the lack of intuitive access to features makes it difficult for users to find the functionalities they need and discourages them from adopting new capabilities. The coordinators’ lack of adoption of the shift scheduling module, a core feature designed specifically for them, reinforces the identified Moment of Misery.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** The workflow data provides clear insights into why users rely on manual processes. The product fails to deliver a faster experience compared to the benchmark, which could explain the low adoption of certain modules.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** For drivers, the effort required to capture data for compliance and reporting adds unnecessary complexity to their daily workflows, leading them to skip essential steps and rely on manual workarounds. This reinforces the need for a simplified product that seamlessly integrates compliance and reporting into everyday activities without adding administrative burden. Leveraging AI-driven predictions can further optimize their work, enabling better decisions rather than relying solely on past experience.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** UXR-11 · Driver, 6 yrs "Every update adds a button. Nothing gets removed. The 'start route' I use 30 times a day is now buried under features I've never touched."
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Avg daily time lost (manual workarounds)	31 min	~9 min	3.4× increase
Accounts citing complexity as churn reason	4 of 5	1 of 8	Structural shift
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Drivers who are familiar with their routes, as well as those navigating unfamiliar routes. Experienced drivers need speed and simplicity. New drivers need guidance and discoverability.The tension between growing product complexity and everyday operational efficiency.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Eliminate the tension between product complexity and everyday operational efficiency by simplifying the user experience and reducing unnecessary manual administrative tasks.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** The expected outcome is increased driver adoption by simplifying the user experience and seamlessly embedding administrative tasks into daily operational workflows, without adding extra effort.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Measure workflow efficiency and track positive trends in operational performance, while observing a shift in user feedback from recurring complaints towards more positive and constructive suggestions for product improvement.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Continue to maintain and enhance the product’s core strengths, such as live dispatch visibility and route optimization, while ensuring that simplification does not compromise compliance and reporting capabilities.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** 6 months to monitor after the improvements are done
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on driver feedback highlighting that frequently used features are increasingly buried beneath unnecessary functionalities, a 3.4× increase in average daily time lost to manual workarounds (from 9 to 31 minutes), and 4 out of 5 churning accounts citing complexity, I believe that simplifying the user experience and reducing unnecessary administrative tasks for drivers navigating both familiar and unfamiliar routes will result in increased product adoption and improved operational efficiency by seamlessly embedding administrative tasks into daily workflows.

Success will be measured by a 25% reduction in average daily time lost to manual workarounds, supported by positive trends in workflow efficiency and a shift in user feedback from recurring complaints towards constructive suggestions for product improvement.

I will protect the product’s core strengths, including live dispatch visibility, route optimization, compliance and reporting capabilities, and will make a go/no-go decision six months after implementing the improvements.
