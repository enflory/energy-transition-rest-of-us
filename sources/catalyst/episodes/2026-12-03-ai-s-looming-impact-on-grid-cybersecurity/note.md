---
episode: "AI’s looming impact on grid cybersecurity"
published: "2026-12-03"
guest: "Jason Christopher, senior vice president of AI, cybersecurity and resilience, Energy Impact Partners (Kann's colleague)"
threads: [grid-operations, ai-applications, data-center-power, geopolitics]
proposed_threads: [cybersecurity]
source_transcript: "transcript.md"
note_version: 1
---

## The question

Now that attackers have AI, how scared should we be of a cyberattack taking
down the US power grid?

## The answer

Concerned rather than afraid: Christopher's view is that AI mostly lets
attackers do what they already did much faster, and that speed is what he
expects to overwhelm defenders who have not finished the basics. But the basics still keep
attackers out, AI helps defenders too, and the interconnected grid can lose a
single site without a blackout; the soft spots he names are vendors in the
supply chain and, once Kann raises it, data centers running entirely on their
own onsite generation. Asked whether the US will stay free of a cyber-caused
outage for the next decade, he does not take the bet, and argues instead for
assuming incidents can happen and judging the grid by how fast it recovers.

## The argument

Christopher starts from how a grid attack is built. Attackers usually get in
through a utility's enterprise IT, where employees browse the web, but the
damage happens in operational technology (OT), the equipment that runs
generation, transmission and distribution. Historically the barrier between
the two was skill: crossing into OT meant understanding utility engineering and
industrial protocols, which only a small fraction of attacker groups could do,
so OT attacks were rare but high-impact. Kann's recap of why the US has, as
far as anyone knows, never had a major cyber-caused blackout credits the grid's
complexity and utilities' investment in defense. Christopher's answer leads
elsewhere. He acknowledges that utilities constantly thwart attempts at the IT
perimeter, but says getting past the perimeter is "trivial" and attackers do
reach OT in some cases. He leads with the grid's engineering, since losing
one plant just means the utility buys power from somewhere else (so there may
have been incidents never talked about or seen), and also points to the
difficulty of reliably executing an attack, and to motive. The actors who want
Ukraine and Poland to know they are inside their systems probably have no
current reason to do the same here, though that could change if geopolitics
shift.

What AI changes, in his telling, is speed more than kind. He says novel
attacks will probably follow, but what he sees now is attackers doing the same
things faster, and he walks the kill chain to show where. Reconnaissance, such as
finding the engineer most likely to click a bad link, now takes a very short
time, and AI can tailor the malware too. Mapping the network from IT toward OT
is getting faster but, he thinks, still takes time, because AI needs context
and context comes from exploring systems. Inside OT the attacker must move
delicately, because old equipment can trip from a careless scan and cause an
outage the attacker did not intend, so working out what can be controlled is
slow work; he gives no AI-era estimate for it. The last stage, buying matching
equipment and testing malware offline, used to be long as well, and he argues
AI is shrinking that lab time very quickly.
Net, a chain he would have described to a utility a decade ago as taking maybe
a year may now take months or weeks, depending on how quickly the attacker
moves. That compression, not a new capability, is what he expects to overwhelm
defenders. It may carry a second-order cost too: the flood of AI-discovered
vulnerabilities is pushing defenders to patch fast, and he relays reporting
suggesting that some recent outages came from defenders "maybe" cutting corners
rather than from AI attackers. These appear to be the outages Kann mentioned
earlier, at "major, often federal institutions," though neither speaker says
so outright.

He rejects the doomsday reading and calls this a technology challenge. The gap
AI exploits is largely the defenders' own backlog: every security team knows
where its "skeletons" are, systems left untouched for a decade for lack of
budget, and a tireless automated adversary will find them. But the remedy is
the same basics, which he says will keep an attacker out "even if it is an AI
swarm," so what defenders need is budget and resources. Defenders get AI too,
for example agents that take over first-line alert triage. The softer targets
lie elsewhere. Many utilities have well-invested perimeters, he says, so the
smarter route is a vendor they depend on, which short-circuits the kill chain,
and the industry has not invested in the firmware and software inside its
hardware. Kann offers a counterintuitive corollary, that an old oil-filled
transformer with no intelligence is a poor target. Christopher agrees, framing
it as his principle that more digitization brings more cyber risk, and points
to Cyber-Informed Engineering: for some assets the simplest defense is never
connecting them and running them manually, which removes that asset's cyber
risk.

Data centers may turn the grid's main protection inside out. Kann raises,
with an "I assume" and a caveat that such sites may also have backup power,
that a data center running entirely on its own behind-the-meter generation is
a single point of attack, without the redundancy that let Poland's attacked
solar, wind and combined heat and power sites go down without an outage.
Christopher calls it "the interesting inverse" and accepts the premise.
His evidence is by analogy, from physical strikes on data centers in the
Russia-Ukraine war and a recent Microsoft outage, which he uses to ask what
happens when the data and systems people rely on can't be reached. For an adversary seeking massive disruption without firing a
missile, cutting a data center's power is a plausible new target, so he says
operators should walk through it in a planning exercise and perhaps isolate the
plant and run it manually.
On whether the US record survives, he answers with a posture rather than a
prediction: treat cyber incidents like weather, plan for failure, and measure
success by whether the lights stay on and come back quickly.

## What you need to know first

- **IT versus OT.** IT is a utility's business computing: email, billing,
  employee records. OT, which he also calls industrial control systems, is
  where a digital signal physically opens a switch or turns a turbine on or
  off.
- **Cyber kill chain.** The sequence of steps any attack on industrial control
  systems must pass through, from reconnaissance to the attack itself, which he
  likens to laws of physics.
- **Cyber-Informed Engineering.** An effort he attributes to Idaho National Lab
  and the Department of Energy to weigh the cyber risk of digitization while a
  system is being engineered.
- **Behind-the-meter bridge power.** Generation, often gas, built on a data
  center's own site so it can run entirely off-grid for a period, to move
  faster than a grid connection allows.

## Details worth keeping

- For a lot of utilities, Christopher says, attribution is not the thing to
  fixate on. With a "magical unicorn" analogy he argues that understanding how
  attacks work and how to prevent them matters more than hunting the attacker. He lists the usual
  nation-states as Russia, "Korea" and China, as the transcript renders it.
- He rejects the idea that humans are the weakest link: they are the most
  targeted attack vector, and the fix is "patching the human." Entry does not
  always need a human mistake, though, and attackers expect many failed
  attempts. His examples include a malware-laden USB stick handed out at a
  conference and an engineer charging a phone off the engineering workstation.
- His canonical AI defense tool: a security operations center traditionally
  triages alerts through three tiers of analyst. AI agents can now handle the
  first tier, with the junior analyst managing them and escalating, keeping a
  human in the loop.
- The CrashOverride malware used in Ukraine was automated: it identified a
  target's specific substation protocol (his example is the European standard
  IEC 61850) and deployed a matching package. Pre-packaged or custom, malware
  still needs a test bed before an attacker trusts it.
- An unrestricted AI model sold by subscription, which he calls "EvilGPT," will
  do reconnaissance and tailor malware on request.
- On hardware, he says the industry accepts risk in embedded code it does not
  understand; his hypothetical example is a piece of code "from like 1982"
  that may still be in production.
  Finite State, which he calls "one of our companies," works on software bills
  of materials, inventories of the software inside a system. He also mentions a
  new executive order requiring the grid sector to understand critical software
  and hardware coming from other countries.
- The 1990s and 2000s, when internet networking first reached substations, were
  a "Wild West" of amateur intrusions, but little else was connected then. The
  problem set is the same; the impact, connectivity and speed are greater.
- Kann's uptime parallel: data centers want grid connections because the grid
  is reliable, and one on behind-the-meter power probably won't reach "four
  nines or five nines" of uptime. He argues cyber risk follows the same logic.

## Claims worth citing

All figures as stated on 2026-12-03 and attributed to the speaker, not verified
independently. The attack timelines are one practitioner's estimates of a
situation he describes as changing very quickly.

- Industrial Cybersecurity Survey of about 700 security professionals: over a
  third reported a cyber incident this year, described as the largest annual
  jump in the survey's nine-year history, and 72% of those incidents (not of
  respondents) caused some facility or system downtime. The transcript does not
  say who the respondents work for, so do not read it as a utility-only figure,
  and the size of the jump is not given. Kann says Christopher authored it; Christopher does
  not discuss the figures. (Industrial Cybersecurity Survey, cited by Kann)
- No major US blackout has been caused by a cyberattack "as far as we know."
  Ukraine had two, in 2015 and 2016, that cut power to hundreds of thousands of
  people. (Kann)
- Attacker pool, offered with "let's say": thousands to hundreds of thousands
  of groups with IT skills, against "maybe dozens" capable in OT. Illustrative,
  not a count. (Christopher)
- Regulated utilities have had mandatory cybersecurity standards since 2008,
  which he names as NERC CIP without spelling it out and also describes as "15
  years plus." The sector hyper-invested in IT security for about 20 years and
  pushed hard on OT only in maybe the past 10. (Christopher)
- The group that attacked Ukraine hit Polish renewable sites remotely in
  "December of last year," without causing an outage. He says they hit
  renewable sites "because" Poland had for the first time got "like 25%" of its
  energy from renewables, and offers no further evidence for that motive.
  (Christopher)
- Kill chain stages, before AI versus now: reconnaissance from months to "days,
  minutes, hours"; mapping internal systems from "maybe nine to 12 months" in
  the Ukraine attacks, "depending on how fast and voracious the adversary was,"
  to still "weeks to months"; learning the OT side "also takes months," with no
  AI-era figure given; offline malware testing used to take "months, maybe a
  year or longer." (Christopher)
- A lab environment of interoperating robotic arms set up in hours rather than
  the typical weeks, which he attributes to an Anthropic release the transcript
  renders as a "model hardware standard," probably garbled. It is an analogy for
  attacker lab setup, not a measured attack. (Christopher)
- OT devices are commonly 20, 30 or 50 years old. (Christopher)
- His recovery analogy: a severe event like Hurricane Sandy left millions
  without power for maybe two weeks, but power was restored in two weeks, while
  minor events may see it back in an hour. Offered as the model for cyber
  incidents, not as a cyber figure. (Christopher)

## Where it's contested

- **Perimeters: trivial or robust?** Christopher calls getting past the
  perimeter "trivial," yet later says a lot of utilities have invested well in
  perimeters that "may be really robust," his reason vendors are the softer
  route. The two are not reconciled on air.
- **Motive is load-bearing and untested.** Part of the explanation is that the
  relevant actor "probably" has no reason to attack the US now; the episode
  does not explore what would change that.
- **The existential framing is Kann's.** The monologue invokes exponentially
  expanding AI and possible "recursive self-intelligence," and "superpower on
  offense" is Kann's phrase. Christopher's own alarm is specifically about
  speed; asked how much risk swarms of agents add, he calls the speed and scale
  "almost unquantifiable right now."
- **The basics versus the flood.** He says the basics will hold, but also that
  vulnerabilities are surfacing so fast it is "almost impossible" for a human
  team to address them, and that defenders lack budget for the basics. The
  defensive case rests on one worked example (he says there are a dozen more);
  on hardware and firmware he says "we're not there yet." Kann builds on rather
  than tests this optimism.
- **Outages blamed on AI.** Kann's own version is "maybe," "hard to say," the
  outages he mentions are at "major, often federal institutions," and neither
  speaker names them.
- **Digitization, not age.** Christopher agrees with Kann that newer, smarter
  equipment is easier to attack, but grounds it in digitization and connection
  rather than age. Elsewhere he describes OT devices 20 to 50 years old as
  fragile under careless scans.
- **The data center case is by analogy.** No cyberattack on onsite generation
  is cited, and his sentence on the Ukraine strikes breaks off at "a steep
  drop-off" without saying of what.
- **The ten-year bet goes unanswered.** He states the resilience view as "an
  incident will happen," then softens it to "can and possibly will happen," and
  gives no odds.
