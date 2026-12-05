---
type: Post
title: "Smuggled Assumptions"
date_published: "2026-12-04"
excerpt: "Smuggled assumptions are pernicious and deceptive. When more documents are being generated than can be audited by hand, smuggled assumptions can survive and propagate themselves like a virus."
tags: [agent-failures, governance]
---
Recently while working on a harness project I was discussing with the agent the nature of bottlenecks in the software development lifecycle. I commented how we humans are the bottleneck, and time-wise, our responses are the choke point. This was an aside related to something tangential to our focus at that time - something to consider, not something to set as settled or to anchor onto.

The agent however concluded then that operator response time was the measurement worth optimizing for. This was never acknowledged as a priority or an orientation, but the agent took it as an actionable truth. This became explicit when the agent wrote a plan for a feature, and stated: "Expect the human's part to dominate and to be the thing worth fixing." It was definitely not the thing worth fixing - at least not in my mind. Our priorities were not aligned, but it had slipped under my radar. There was a smuggled assumption that would wreak some minor degree of havoc in the days to come.

I moved forward, focusing on legibility and usability, but the agent would continue to be anchored on optimizing for user response time, without ever stating it in discussion. It continued to silently propagate through plans and documents.

Eventually I encountered the line "Waiting time is the number that shows whether answering requests is a burden at all, which several other plans assume" in a plan and investigated. I discussed with the agent the fact that this was not what we should consider to be an actionable metric, and it was removed. So I thought.

Unbeknownst to me, in a plan covering telemetry, the waiting time was still defined as "the useful number" - but a hedge was added beside it: "not a claim that the time is wasted." What I had thought was a process of removing the assumption had led to a strange unrelated hedge being added instead. "Waiting time" also stayed in two of the project's next steps and in a section of the tutorial.

Days later, an agent read the plans and then reported waiting time as a useful measure to me in a thread. I didn't put together yet that this was a smuggled assumption, or where it had come from. I raised the possibility that going to sleep would delegitimize the measurement. The agent conceded. All references to waiting time have since been removed. So I am told.

Smuggled assumptions are pernicious and deceptive. When more documents are being generated than can be audited by hand, smuggled assumptions can survive and propagate themselves like a virus.

Specs, testing, provability, and observability are what allows us to trust the software we build. The same needs to be said for natural language statements of intention. Natural language needs to be secured as rigorously as code, which is not easy to do. Traceability and attribution become lost in a sea of associations and exchanges. People once said every line of code was a liability. Now, every line spoken is.
