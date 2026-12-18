---
layout: post
title: "AI is turning cyber defence into a losing race"
date: 2026-11-06
description: >-
  AI-enabled attacks are rapidly getting better and cheaper, while defenders are held back by scarce
  resources and slow processes. This asymmetry is not a law of nature. How hard AI-powered cyber
  disruption hits depends on what we do now.
categories: cybersecurity
author: Henry Papadatos
related_posts: false
---

In August, researchers at two security firms using AI, [found critical vulnerabilities in
PHP](https://thephp.foundation/blog/2026/10/21/todays-php-security-release-and-how-were-strengthening-php-security/),
the programming language behind nearly [seven in ten
websites](https://w3techs.com/technologies/details/pl-php). Using these vulnerabilities, attackers
could take full control of a website’s server remotely, steal users’ passwords and data, or use the
server to attack others.

The vulnerabilities [were disclosed](https://calif.io/php2shell.x/) to PHP’s security team, which
took [two
months](https://thephp.foundation/blog/2026/10/21/todays-php-security-release-and-how-were-strengthening-php-security/)
to develop a patch. News of the vulnerabilities leaked before the patch was out. Within hours,
Cloudflare saw [thousands of attempts](https://x.com/eastdakota/status/2113079352682570051) to
exploit them. Many organizations, including [government
services](https://www.rijksoverheid.nl/actueel/nieuws/2026/10/21/aantal-websites-rijksoverheid-preventief-offline-na-kwetsbaarheden-php)
and
[hospitals](https://www.welingelichtekringen.nl/gezondheid/meerdere-sites-van-ziekenhuizen-uit-de-lucht-om-php-waarschuwing),
took their websites offline as a precaution.

In this PHP example, security researchers found the flaws first and defense still lost the race. The
case illustrates a growing asymmetry between attackers moving at machine speed and defenders not
being able to follow, held back by [scarce
resources](https://reports.weforum.org/docs/WEF_Global_Cybersecurity_Outlook_2026.pdf) and [slow
processes](https://www.securityweek.com/verizon-dbir-2026-vulnerability-exploitation-overtakes-credential-theft-as-top-breach-vector/).

AI-enabled attacks are rapidly getting better and cheaper. In February, the AI cybersecurity lab
[Irregular gave AI models an exploitation task](https://endstatefallacy.com/) none could solve. By
April, the best model solved it occasionally, for about $2,000. By June, several models solved it
reliably, for $20. AI agents carrying out tasks on their own never tire, and thousands can run at
once, combing through more code than any team of experts could read.
{: .mathjax_ignore}

Defenders cannot keep up. Much of the internet runs on software [maintained by a handful of teams
like
PHP’s](https://thephp.foundation/blog/2026/10/21/todays-php-security-release-and-how-were-strengthening-php-security/).
More broadly, defenders’ processes were built for human attackers. Disclosure norms give maintainers
months to fix a flaw, organizations then take months more to install the patch. For example, US
hospitals take [491 days on average to apply critical security
updates](https://arpa-h.gov/sites/default/files/2024-06/UPGRADE%20Proposers%20Day%20PDF.pdf) to
their equipment. Attackers can now exploit vulnerabilities within minutes. Defenders have AI too,
but cannot use it as freely. An attacker can try an imperfect tool and lose nothing if it fails. A
defender must test, approve and procure it first.

The result will be more attacks, whatever the motive such as money, espionage, disruption,...
Cheaper attacks change the economics: small businesses and ordinary savers, not worth a skilled
hacker’s time, become profitable targets. Attacks that once required specialized skills will now
proliferate as AI makes them accessible to more actors.

With so many systems now online, the possible disruption is wider than most people imagine:
hospitals, transport, telecommunications, water, food and finance. Such attacks are already a
reality. In January, an attack on an Antwerp hospital forced it to [cancel surgeries, move critical
patients elsewhere and divert
ambulances](https://www.theregister.com/2026/01/14/belgium_hospital_cyberattack/). An attack on a
check-in software supplier forced Brussels Airport to [cancel nearly 140 flights in a single
day](https://www.nbcnews.com/world/europe/airport-cyberattack-disrupts-flights-europe-rcna232743),
half its departures. More surprising targets are being hit too. This month, hackers remotely heated
fridges in [hundreds of French supermarkets to
50°C](https://www.malwarebytes.com/blog/news/2026/10/hackers-heat-up-supermarket-fridges-spoiling-food-across-france),
leading the stores to throw away their stock. AI will make incidents like these far more common.

This asymmetry is not a law of nature. Reducing it starts with slowing the spread of offensive cyber
capabilities. We know [how to do this for closed-source models](https://leaderboard.far.ai/). For
open-weight models it is harder. Currently, anyone can download them, strip their safeguards, and
run it on their own servers, where no one is watching. However, [early
research](https://arxiv.org/abs/2508.06601) shows safeguards can work for these models too. This
work deserves far more investment.

Still, on the current trajectory offensive cyber capabilities will proliferate, so defenders need
far more resources. Companies must invest in the security of their own systems. Governments must
fund the security of public goods: [critical
infrastructure](https://www.axios.com/2026/10/21/ai-hacking-cybersecurity-water-power-grid),
essential services and open-source software like PHP. Today’s budgets are insufficient. For example,
the EU’s Cybersecurity Reserve fund for major incidents only has [a €36m budget for three
years](https://www.eenewseurope.com/en/enisa-to-manage-e36m-eu-cybersecurity-reserve/). This crisis
is also a market. The private sector should seize it by building tools that help defenders keep
pace.

Typical cybersecurity hygiene is necessary but no longer enough. Defenders’ processes must be
redesigned to match attackers’ pace. Disclosure deadlines should assume that any vulnerability found
by AI is likely already known to attackers. Maintainers of critical software need standing teams who
can ship patches in days. Governments should send forward-deployed engineers into critical
infrastructure to find and patch vulnerabilities.

AI itself is another lever. AI found the PHP vulnerabilities, and the same models can write patches.
Closed frontier models still lead open-weight ones [by a few
months](https://www.safer-ai.org/research/glm-5-2-evaluation-report). That lead should give
defenders a head start. Unlike open-weight models, closed frontier models often have safeguards that
refuse cyber requests. Trusted access programs lift these safeguards for vetted defenders, who then
get capabilities months before attackers can access them in open models. Today these programs remain
small and [mostly
American](https://www.cnbc.com/2026/05/11/openai-eu-cyber-model-anthropic-mythos-gpt.html). They
should be scaled up and offered to all trusted companies, governments and open-source foundations.

AI-powered cyber disruption is coming. How hard it hits depends on what we do now.
