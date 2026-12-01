---
title: "I audited four months of agent logs and my own article was wrong"
description: "The first draft said automated reviewers were 91% of the bill. Every session on disk said 7%, and pointed at a cost I had never heard of: prompt-cache writes."
pubDate: 2026-12-01
tags: [agents, engineering, cost]
draft: false
---

I spent an afternoon auditing my coding agent's costs, wrote a confident article about what I found, then widened the sample from fifteen sessions to every session on disk. The headline number moved from 91% to 7%, and the thing I had been optimizing turned out to be the third-largest line item.

Then I kept going, and found a cost I had never heard of that was larger than all of them combined.

This is the version with the full data. It is four times longer than the version where I was right, because every paragraph in the first draft had to be re-checked against a wider window.

## The first draft, and why it looked convincing

Fifteen recent sessions. I grouped every automated-reviewer call by model:

```
reviewer model        calls      cost      input tokens    cache reads
model A                  27     $8.922        1,752,040      3,886,720
model B                 871     $2.307       33,055,744     44,812,827
```

Twenty-seven calls, $8.92. Set against a main conversation that had moved 1.13 billion tokens for free on a flat-rate plan, that looked like the whole problem. I wrote that 91% of my bill came from 1.4% of the requests, with a tidy explanation for why nobody notices: dashboards show the biggest number rather than the most expensive one.

The reasoning was internally consistent. The sample was fifteen sessions because those were the ones I had worked in that week. They felt representative. They were not.

So I ran the same grouping across all 148 reviewer transcripts and every session file on the machine, back to September.

```
all reviewer transcripts:  3,972 calls   $36.18
```

## What the wider sample shows

```
reviewer model        calls      cost       input tokens     cache reads
model A                 111    $27.34        5,405,229       11,933,184
model B               3,498     $8.65      132,310,485      197,918,958
model C                  36     $0.05          437,559          386,880
model D                  12     $0.03          285,951           67,020
model E                   9     $0.02           81,369           27,648
```

The ordering held. Model A is still the expensive reviewer, still most of the reviewer spend: 111 calls, $27.34 of $36.18.

The denominator changed completely. Across the same period, total spend was $510.46 over 10,371 billed requests, with reviewers at $36.18, which is seven percent.

And the last month, where the interesting traffic actually lives:

```
since 2026-11-01: $81.89 over 6,244 requests
  model F           270 reqs   $59.27   72%
  model G         5,361 reqs   $19.92   24%
  model H           607 reqs    $1.48    2%
  reviewer A          4 reqs    $1.22    1%
```

Reviewer A, the entire problem in the first draft, is 1.2 dollars of the last month's 82. Its spectacular $0.33-per-call average was real. Only four calls happened in that window.

## The 82% that came from one decision

The all-time chart has an entry that dwarfs everything:

```
model F    3,730 reqs   $420.39   82.4%   (September 2026)
```

Four hundred and twenty dollars on one model, in one month, in September. It ran 3,730 requests and stopped. Whatever deployment that was, it cost more than every other line item on this machine combined, and it is invisible in every recent window.

This is the failure mode of a convenience sample, and it is worse than the one I was warning about in the first draft. Fifteen recent sessions showed me a 27-call anomaly. A four-month window showed me a 3,730-call anomaly that the recent sessions could not see, because it had already ended.

Neither number is the cost structure. The cost structure is that one decision in September was worth eleven times everything the reviewers have ever spent.

## The shape of a session

Session-level data explains why my chosen sample was so misleading. Across 282 sessions with usage records, the top five by token volume held 35.4% of all tokens:

```
    939M tok   2,493 reqs   $  8.41
    380M tok     930 reqs   $116.72
    341M tok     715 reqs   $  0.34
    317M tok   1,454 reqs   $101.36
    252M tok     688 reqs   $  6.47

median session: 0.7M tokens, 19 requests
```

The largest session moved 939 million tokens for $8.41. The second moved 380 million for $116.72: a fifth of the volume, fourteen times the price, because it ran on a metered model while the first ran flat-rate.

The median session is 19 requests and 0.7 million tokens. My fifteen-session sample came almost entirely from the tail, and the tail is where unusual traffic lives. Auditing by opening your recent windows means auditing your most atypical work.

## The cliff analysis, which turned out to be right

The part of the first draft that survived widening is the cliff, and it got clearer.

```
111 reviewer calls, $27.34 total
   12 calls over 256K input:   $19.02   70%
   99 calls under 256K input:   $8.32   30%
    mean per call:              $0.246
```

Twelve calls out of 111 were 70% of the reviewer spend. The mean of $0.246 describes none of them.

This is a whole-request reclassification rather than a surcharge on the overflow, and it is common enough that an analysis of vendor pricing pages names it a *cliff* ([Digital Applied](https://www.digitalapplied.com/blog/long-context-pricing-thresholds-llm-cost-cliffs)). OpenAI reprices at 272K, xAI and Google at 200K, Anthropic has none up to 1M. Their worked example: on a 200K-threshold model, 201,000 tokens bills 2.02× what 199,000 bills. One percent more context, double the input cost. They put the payoff for staying under the line at 56 to 61 percent per request, and note that caching does not help, because cached input reprices with everything else.

I had been thinking of the reviewer's context as "mostly cached, therefore cheap." It was mostly cached, at double.

## The percentiles that make the cliff unavoidable

Across 40,661 requests with usage records, context size is not a normal distribution and the mean is useless:

```
  p50        91K
  p75       142K
  p90       344K
  p95       503K
  p99       756K
  max    14,988K

  over 100K:  41.7% of requests
  over 200K:  19.2%
  over 256K:  14.9%
```

Nearly fifteen percent of my requests sat above a 256K threshold. That is not an accident; it is the steady state of long agent sessions. Any model with a 256K or 272K cliff will bill roughly one in seven of my requests at double, indefinitely, and the p50 says nothing about it.

This is why average context size belongs nowhere in a cost model.

## The cost nobody mentions: cache writes

Here is where the audit stopped being about the reviewers at all. Splitting cost by token type, across every metered request on the machine:

```
model              input$   output$   cache-read$   cache-write$
model F             0.02     27.30        226.01        167.06
model G             20.01      1.88         37.39          0.00
model H             14.23      1.18          4.55          0.00
model I              1.58      0.71          2.38          0.00
model J              1.73      0.16          1.54          0.00
model K              1.26      0.08          0.14          0.00
```

Cache *reads* are the biggest line for the metered model, which I expected from the research. Cache *writes* are the second, at $167, which I did not expect at all.

A cache write is what you pay to create a cache entry. It is priced above ordinary input, because the provider stores your prefix for later reuse. On Anthropic it runs at 1.25× the input rate, and the pricing analysis above notes that this compounds with the long-context multiplier: on a model with a 272K cliff, a cache write above the line costs the long-context write rate on top of the doubled base.

Then I found where those writes came from:

```
total cache-write cost:  $166.74 over 3,291 write events
sessions with writes:    39 of 282
top three sessions:      $42.26 (271 writes)
                         $35.98 (664 writes)
                         $35.55 (728 writes)
```

Thirty-nine sessions out of 282 ever paid a cache write. Three of them paid $114 between them, 68% of the total. And every one of those 39 sessions ran on the same metered model, in September.

So the honest breakdown of my September is not "one expensive model." It is that model, and within that model, a cache-write pattern that cost $167 before generating any output worth mentioning. Output was $27. I had been reasoning about agent cost as a function of what the model writes. On this data, what the model *remembers* cost six times more.

![Stacked bar chart: $510.46 of billed requests split into a $420.39 September model, $36.18 of reviewers at 7%, and $53.89 of everything else. The $420.39 segment expands into cache reads at $226.01, cache writes at $167.06, and output at $27.30. Below, a context-size ribbon marks p50 91K, p90 344K, p95 503K, and a 256K threshold with 14.9% of requests above it.](/images/agent-cost-attribution/where-the-510-went.svg)

*Both bars share one scale, so the reviewer sliver is its real share of the bill and not a share of a window.*

## Why cache writes dominate and why nobody sees them

Prompt caching is sold as the fix for the input-token problem. The mechanism: keep a stable prefix, let the provider cache it, pay a tenth of the input rate on every subsequent read. That is real, and it is why cache reads show up as a small fraction of what they would have cost uncached.

But the write is not free, and in agent sessions the prefix is not stable. Every time a session crosses a compaction boundary, starts a new branch, or resumes with a different prefix, the cache is recreated. Every tool result inserted in the middle of the conversation invalidates the cached prefix. In a 300-round session with 200 tool calls, you can plausibly pay dozens of cache writes.

I never saw this because no dashboard shows a cache-write line. The usage records do, in a field I had been skipping because it is zero on flat-rate models and easy to assume is always zero.

The research on this is consistent. The token-consumption study ([arXiv:2604.22750](https://arxiv.org/html/2604.22750v3)) notes that caching is essential for agent cost precisely because trajectories keep growing, and that even with caching, input dominates. What none of the papers I read quantify is the write side, which on my data is where the metered cost actually concentrated.

## The tool traffic behind the context

If input tokens dominate agent cost, the question is what fills them. Every tool result from every session:

```
calls  tool        median   p90      total
36087 bash          1.8K   14.0K    220.3MB
10016 read          5.1K   17.5K     78.1MB
 3816 grep          2.9K   22.2K     33.5MB
 4014 edit          3.0K   23.6K     30.0MB
 2006 eval          3.1K   13.7K     12.7MB
 1658 write         0.9K   11.7K      6.2MB
  314 web_search   11.9K   30.2K      4.2MB
 1453 todo          1.9K    3.5K      3.0MB
```

62,438 tool results totaling 389 MB. Bash is 36,000 calls and 55% of the bytes with a median of 1.8 KB. That combination is the story of agent context bloat: not a few enormous outputs but tens of thousands of small ones, each becoming permanent context.

1,661 results exceeded 30 KB. Those are the threshold crossers. The other 60,777 still accumulate, and every one is re-sent on the next round and every round after. A 2 KB result from round 4 is re-transmitted 300 times in a 300-round session. The arithmetic is not intuitive and no dashboard will show it.

This is also the hidden cost of every individual action: 62,438 results is 62,438 contributions to a prefix that either gets cached at a write premium or re-sent at full input rate.

## Eighteen percent of reads were reads of something already read

The duplicate-read problem is easy to describe and hard to notice in the moment. Across 10,016 read calls in the corpus, 1,849 returned a file path that had already been read in the same session:

```
read results:      10,016
duplicate reads:    1,849   (18.5%)
wasted bytes:       7.2 MB
```

7.2 MB is not a large fraction of the 389 MB total, because second reads tend to be smaller, and some duplicates are legitimate: a file genuinely changes and needs re-reading after an edit. But 18.5% is high enough that it is a behavioural problem, not an accident. The agent forgets what it read forty rounds ago, because forty rounds of tool output sit between then and now, and reading again is cheaper for it than searching its own history.

That is the same mechanism as the paper's finding about expensive failed runs being dominated by repeated views and edits. The smoking gun in their data was redundancy concentrated in high-cost runs. Mine is redundancy distributed evenly, which is arguably worse: it means every session pays a tax rather than only the failing ones.

## Seven percent of tool calls failed

While counting results I also counted errors:

```
tool results:  62,462
errors:         4,491   (7.2%)

bash    2225
edit     618
read     318
write    294
eval     268
grep     124
```

A seven percent failure rate on bash is normal for agent work, since probing commands fail constantly and failing is how the agent learns the shape of a repository. But failures are not free. A failed command still returns output, that output becomes context, and the retry that follows becomes more context. Roughly one in fourteen tool calls costs twice: once to fail and once to succeed.

I do not have a good model for what fraction of my 6.3 billion main-conversation tokens came from retried failures. It is not 7%, because a failed bash call is usually cheaper than a successful one. But it is not zero either, and it belongs in the list of mechanisms rather than the list of anomalies.

## Thinking tokens are 41% of everything generated

I had assumed output tokens were mostly the model talking. They are not:

```
requests 42,991   input 348M   cache-read 5,947M   cache-write 47M
output 40.25M     reasoning 16.42M   (41% of output)
```

Across 42,991 requests, 41% of generated tokens were reasoning tokens, which are billed at the output rate and then discarded, since `omitThinking` was on and they never reached the transcript.

By model:

```
model                        reqs    out     think    share
free model L                  394   0.20M   0.15M     74%
free model M                  419   0.13M   0.09M     74%
model H                     16,676  15.28M  10.83M     71%
model I                       150   0.05M   0.04M     69%
model K                     2,974   1.65M   1.00M     60%
```

Seventy-one percent of my main model's output is invisible reasoning. That is not a bug; on a flat-rate plan it costs nothing and on a metered plan it is the price of a model that thinks before it writes. But it means any cost model built on "output tokens are the model's answer" is off by a factor of two and a half.

## How long these sessions actually run

One more piece of context that makes the cost numbers legible. Across 193 sessions with usable timestamps:

```
median span:            369 minutes  (6.2 hours)
p90 span:             7,383 minutes
max span:            34,175 minutes  (23.7 days)
median assistant rounds:  59
p90 rounds:              580
max rounds:            2,775
```

The median session runs 59 assistant rounds. The p90 runs 580. A session at p90 has a context that has been re-sent 580 times, and every one of those returns re-included in the next prompt.

This is the arithmetic nobody writes down: 580 rounds times an average context of, say, 200K tokens is 116 million tokens of input for one session. At a dollar per million input that is $116. That is the actual cost driver, and it explains the $116.72 session in the table above more directly than any model choice does.

The p90 span of 7,383 minutes is over five days, which tells you that "session" here does not mean "sitting." These are long-running workspaces resumed across days, accumulating context the entire time. Every resume re-establishes a prefix, and on a metered model, several of those resumes pay a cache write.

## The auxiliary traffic, at full scale

Fifteen sessions spent 57 million tokens outside the main conversation. The full corpus spent 156 million across 3,710 auxiliary calls:

```
calls   purpose                 tokens
 1528   auto-thinking            2.7M
  799   job-widget              10.2M
  553   job-caption              8.1M
  477   composer-prediction     84.5M
  154   recap                   40.7M
   65   title                    1.1M
   60   compaction:advisor       3.8M
```

Two dominate: predicting what I might type (84.5M) and summarising sessions I had gone idle in (40.7M). Together, four-fifths of all auxiliary traffic.

Neither was load-bearing. I have never used a predicted completion. The recaps I noticed twice. Both were one config line from off, and neither appears in a per-model cost chart because both ran flat-rate.

Across the whole corpus the main conversation moved 6.3 billion tokens. The reviewers, which the first draft identified as the problem, accounted for 0.6% of that. Cache writes, for comparison, were $167.

## Compaction: the cost that pays for itself or does not

723 compactions across 299 sessions. Each is a full-context request: the model reads everything assembled so far and writes a summary.

```
compaction:advisor    60 calls   3.8M tokens
compaction:soft       18 calls   1.6M
compaction:handoff     6 calls   1.4M
```

84 calls and 6.8 million tokens spent summarising context so less context gets sent later. Whether that pays depends on how much session remained after each compaction, and I never measured it. A compaction that fires at a threshold and then saves thirty rounds of 300K context is obviously worth it. One that fires repeatedly in a session about to end is not.

I have no data on which of my 723 were which. That is a gap worth naming rather than papering over, and it is the next thing I would instrument: tag each compaction with rounds-remaining-at-time-of-fire.

## What the measurements cost me

I also tried replacing the expensive reviewer with a cheaper model that published better benchmarks. Both measured on the same trivial prompt:

```
candidate:   3 tokens in 70.5s;  1492 tokens in 115.0s  →  13 tok/s
incumbent: 343 tokens in  5.4s                          →  64 tok/s
```

A 4.9× gap in the wrong direction. A "reply with ok" probe took 200 seconds on the cheaper model and 41 on the one it replaced. The reviewer runs twenty to thirty times a session, so I reverted.

Published tokens-per-second ranked the two models correctly and got the magnitude wrong by nearly half. Benchmarks are ordinal, latency budgets are cardinal.

There is literature on that too. "Token Reduction Is Not Cost Reduction" ([arXiv:2607.12161](https://arxiv.org/html/2607.12161)) argues that per-token price and end-to-end agent efficiency diverge, because a cheaper model needing more rounds can cost more overall. A study of task specifications ([arXiv:2608.25399](https://arxiv.org/html/2608.25399)) found prompt variation did not change run-to-run variance, with median geometric standard deviation stuck at ×1.34. You cannot phrase your way out of a stochastic process.

## What the research predicted

The Michigan/Stanford/MIT study measured token consumption on 500 SWE-bench tasks across eight frontier models, and three findings describe both of my errors.

Agentic coding consumes roughly 3,500× more tokens than single-turn reasoning and 1,200× more than chat, almost all input, because every round re-feeds the accumulated conversation. My 62,438 tool results are the mechanism behind that ratio.

Cost has a heavy tail: the same task run four times varied by up to 30×, and the most expensive problem cost about 7 million tokens more than the cheapest. A fifteen-session window is a sample from that tail. I treated it as the distribution.

And more tokens do not buy accuracy. Performance rose from the cheapest run to an intermediate one, then flattened, with the extra spend going to repeated views and edits of the same files. My logs show 236 KB of redundant re-reads in a single session. If the tail is mostly unproductive exploration, expensive sessions are not the valuable ones, and cutting total spend is not the same as cutting spend per solved task.

Their closing observation is the one I should have started from: models asked to predict their own token cost before running a task reached a correlation of at most 0.39 and systematically underestimated. If the models cannot see the bill coming and the dashboard shows the wrong number, the only instrument left is grouping the records yourself.

## What this does not tell you

Three gaps I want to name rather than smooth over.

I never measured spend per solved task. Every number here is spend per token or per request, and the research is clear that these diverge from value: the paper found accuracy peaking at intermediate cost and flattening above it. If half my expensive sessions were unproductive exploration, then the sessions worth optimizing are not the expensive ones. I could not test this because I do not log task outcomes against sessions.

I never measured the compaction trade properly. 723 compactions at 6.8 million auxiliary tokens is the visible cost. The invisible saving is however many tokens the subsequent rounds did not send. Without tagging rounds-remaining at fire time, I cannot say whether the mechanism paid for itself, only that it ran 723 times.

I never split flat-rate from metered in the main conversation. My largest session moved 939 million tokens for $8.41 while the second moved 380 million for $116.72. That gap is a plan difference, and it means every aggregate "cost per million tokens" figure I could compute here would be an average across two incommensurable pricing schemes. I avoided publishing one for that reason.

The honest summary of the corpus is therefore: 6.3 billion main-conversation tokens, 156 million auxiliary, $510 total, of which $420 was one model in September and $167 was cache writes inside that model. Everything else is rounding.

## The corrected result

| | first draft | full data |
|---|---|---|
| reviewer share of spend | 91% | 7% all-time, ~1% last month |
| dominant cost | reviewers, $8.92 / 27 calls | one model, $420 / 3,730 calls |
| second-largest | not considered | cache writes, $167 / 3,291 events |
| cliff concentration | 4 of 27 calls = 71% | 12 of 111 calls = 70% |
| requests over 256K | not measured | 14.9% of 40,661 |
| auxiliary traffic | 57M / 15 sessions | 156M / 299 sessions |
| main conversation | 1.1B tokens | 6.3B tokens |
| tool results | not measured | 62,438 results, 389 MB |
| reasoning share of output | not measured | 41% |

The cliff finding survived because it is structural: 70% on both samples despite a tenfold size difference. The share-of-total finding collapsed because it depended on a denominator I had never measured.

## A short note on what the dashboard cannot show

Per-model totals are the default view in every tool I have used, and the reason is not laziness: it is the only grouping that is stable across a session. A request's purpose is metadata the harness attaches, and different harnesses attach different things. My logs happen to record `purpose` for auxiliary calls and nothing for main-conversation calls, which is why the main conversation arrives as one indistinguishable blob and the reviewers arrive labelled.

That asymmetry is the root of my original error. The labelled traffic was visible, so I audited it. The unlabelled traffic was 99% of the volume and invisible, so I assumed it was free, and it mostly was, but the assumptions never got checked.

If I were building the logging layer rather than consuming it, three fields would change how this analysis goes:

**Billing class per request.** Metered, flat-rate, or free. Without it, every cost figure requires knowing which plan each model was on and when. I reconstructed this by hand and got it wrong twice.

**Cache write count per request.** A single boolean or counter would have surfaced the $167 in September. The field exists in the usage record; nothing aggregates it.

**Rounds remaining at time of compaction.** This is the only way to know whether a compaction paid for itself, and it is knowable at fire time.

None of these is difficult. All of them are absent from every dashboard I have used, and the absence is why an afternoon of log parsing found things four months of staring at a cost chart had not.

## The numbers that did not survive, and why

It is worth being explicit about what the first draft got right for the wrong reason, because the distinction matters for anyone reading audit numbers from someone else.

The 27-call sample was not fabricated. Every number in it was measured correctly. What made it wrong was that I computed a share of total without measuring the total. $8.92 out of $11 was arithmetically true and structurally meaningless, because the $11 was a fifteen-session window and the machine had ten thousand requests in it.

The cliff ratio was the opposite case. Four calls out of 27 crossing a threshold is 15%. Twelve out of 111 is 11%. Those are different rates, and the 70% concentration matched by coincidence as much as by structure. What actually reproduced was the cost concentration, meaning the fraction of spend from the top few calls, not the fraction of calls crossing. I got lucky and I should say so.

The distinction I now use: a ratio between two quantities measured in the same window is fairly robust to widening that window, because the window cancels. A share of a total requires the total to be right, and a sample total is almost never right when the underlying distribution is heavy-tailed.

That second rule would have saved me the whole correction, and it is cheap to apply: before computing any percentage, print the denominator and ask whether it came from the same process as the numerator.

## Why the expensive model is not automatically the problem

One thing this data made concrete: a model's list price tells you almost nothing about its share of your bill, because share depends on plan structure more than on rate.

My most expensive model by rate ran on a flat-rate plan and cost zero across thousands of requests. My second-most-expensive by rate ran on a metered plan and produced the $420. Those are the same kind of entity, priced identically per token on paper, and they contributed 0% and 82% to the total.

This breaks the usual cost-optimization instinct at the first step. The instinct is: find the expensive model, replace it. The correct sequence is: find the metered traffic, then find the expensive model within it. On my data those are different questions with different answers, and the second one is much smaller.

The corollary is that switching models to save money is often optimizing a share of a share. The reviewer swap I attempted would have moved $8.92 to $0.98, a 90% reduction on 1.7% of the bill, for a 0.8% total saving, at the cost of a 4.9× slowdown in a hot path. The arithmetic was never in its favour; the dashboard had simply made it look like the only lever.

## The uncomfortable part

The single most useful finding in this whole exercise came from a table I only built because I was trying to write a long enough article. Cache writes were $167 against reviewers' $36, and I had never looked at that column because it is zero on the plan I use most.

That is not a methodology success story. It is a story about how far a targeted question gets you versus an open one. I had a hypothesis (reviewers are expensive), I tested it, and I found it false. Had I stopped there, I would have written the corrected version of the first article: same narrow question, wider sample, better numbers. The cache-write line only appeared because the exercise forced me to enumerate token types I had no hypothesis about.

Exploratory analysis has a bad reputation among people who do careful work, because it invites p-hacking and narrative fitting. But the alternative, hypothesis-driven analysis, only finds answers to questions you already thought to ask. The $167 was not a question I had.

The compromise that worked here: keep the hypotheses, and additionally dump every field in the record, once, sorted descending. It costs twenty minutes and it is where the surprises live.

## The checklist, executable

Abstract advice is cheap, so here is the actual sequence I would run next time, in order, with the time each step cost me.

First: enumerate every usage record with a nonzero cost field, sum by model, and print the top ten descending. Twenty minutes. This finds the $420 line that four months of dashboards had hidden, because it does not filter by recency.

Second: for each of those models, split the cost into its four token-type fields and print them side by side. Ten minutes. This is the step that surfaced cache writes at $167, and it only works if you print all four columns even when three are zero on the plan you happen to use.

Third: bucket context sizes into percentiles and count how many exceed 100K, 200K, and 256K. Five minutes. This tells you whether any pricing cliff is live for your workload, which is a yes or no answer that changes routing decisions.

Fourth: group auxiliary calls by purpose and sort by token volume. Five minutes. This found 84.5 million tokens of next-word prediction I had never used.

Fifth, and only now: form a hypothesis about the biggest line and test it. This is where I started, and it was step five.

The order matters because steps one through four are enumerative, and enumeration finds things no hypothesis would. Step five is where the explaining happens, and it is much cheaper once the enumeration has told you where to look.

## What I would do differently

Sort by absolute cost across the longest window available before computing any percentage. A percentage from a convenience sample is a claim about the sample, and I published it as a claim about the system.

Check the time axis. The $420 line item was four months old and invisible in every recent view. Recency bias is not only a narrative problem; it hides completed deployments that dominated the period.

Trust ratios that survive resampling and distrust shares that do not. The 70% cliff concentration reproduced across two samples differing tenfold in size. The 91% share did not reproduce at all.

Measure the distribution, not the central tendency. The p50 context of 91K and the mean reviewer call of $0.246 described none of the calls that mattered. Percentiles and threshold-crossing counts are what a cost model needs, and neither is on any dashboard I have seen.

Break cost down by token type, not just by model. Cache writes were $167 and I had never looked, because the field is zero on flat-rate models and easy to assume is always zero. A four-column table would have found it in September.

Separate metered from flat-rate before ranking anything. Half my apparent optimizations were token-volume reductions on plans where volume had no price. The only way to know is to read the billing field on every usage record, which means parsing logs yourself.

Look for the mechanism before the metric. The 62,438 small tool results are why input dominates; the 14.9% threshold-crossing rate is why the cliff matters; the cache-write pattern is why September cost what it did. None of those is a cost figure, and all of them explain costs better than any cost figure does.

The audit took an afternoon. Correcting it took another hour. Finding the thing I had never thought to look for took a third, and it was the only one that changed what I would do next.
