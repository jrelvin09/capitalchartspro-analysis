# I Let Claude Write My Trading Bot, The Result Shocked Me...

- Video ID: `JulrhP0m9xk`
- URL: https://www.youtube.com/watch?v=JulrhP0m9xk
- Channel: CapitalCharts (@capitalchartspro)
- Upload date: 2026-12-22
- Duration: 6:46
- Views / Likes / Comments (snapshot 2026-12-30): 2639 / 64 / 4
- Word count (transcript): 1091

## Transcript (timestamped)

**[00:00:02]** This bot is trading on its own right now, [music] and I didn't write a single line of it.

**[00:00:05]** Claude did. I just gave it three order flow rules in normal English, and it built a bot that reads the footprint and takes its own trades.

**[00:00:16]** In this video, I'll show you exactly how, step by step. And the strategy you'll see here is just an example.

**[00:00:21]** You can do this with pretty much any strategy [music] you trade. The full prompt and the code are free in our Discord.

**[00:00:30]** [music] So let's go. Quick thing first. I'm using Claude in this video, but you can use whatever AI you want.

**[00:00:37]** Chat GPT, Grok, Gemini, doesn't really matter. The steps are the same. For the charts, I'm using Capital Charts.

**[00:00:45]** That's our own platform, but you can do this in pretty much any software. The reason I use it here is that Claude can plug right into it, so it can read the script manual, check the code, and run a back test without me copying stuff back and forth.

**[00:01:02]** Quick tip before we start. If you just type make me a profitable bot, the AI has nothing to work with.

**[00:01:10]** It needs clear rules, so that's what I gave Claude. Three of them. Let me quickly walk you through them.

**[00:01:17]** Rule one is Delta. In every candle, some contracts get bought at the ask and some get sold at the bid.

**[00:01:23]** Delta is just buyers minus sellers, so if it's positive, the buyers were pushing harder in that candle.

**[00:01:32]** That's really all it is. Rule two is VWAP. That's the volume weighted average price for the day.

**[00:01:38]** You can think of it as the average price everybody paid today. If we're above it, buyers are in control.

**[00:01:46]** If we're below it, it's the sellers. And rule three, my favorite, stacked imbalances. In the footprint, you see at every price how much got bought and how much got sold.

**[00:01:59]** When buyers beat sellers 3 to 1 at a price, that's an imbalance. And when three or more of those sit right on top of each other, somebody is really leaning on the market.

**[00:02:09]** So the plan is simple. We only go long when all three agree. Positive delta, price above VWAP, and at least three stacked buy imbalances.

**[00:02:22]** Shorts are the same thing, just the other way around. Okay, so this is the prompt. And yeah, it's pretty detailed.

**[00:02:30]** That's on purpose. I built it specifically for Capital Charts. First, it tells Claude to read the script manual, so it only uses functions that actually exist.

**[00:02:40]** Then come the three rules, the risk, one contract, 20 ticks stop, 40 ticks target. And at the end, check the script, run a quick backtest, and save it.

**[00:02:52]** You'll find this exact prompt in our Discord, so you can just copy it and use it for your own strategy.

**[00:03:00]** And look at this. Claude reads the manual and writes the bot. The checker finds one small thing, a name that's reserved in the script language.

**[00:03:10]** So Claude just renames it, checks again, and now it passes with zero errors. Then it saves the bot straight into my strategy editor.

**[00:03:19]** And at the end, it tells me what it decided on its own. Like it enters on the next candle and it never adds to a trade that's already open.

**[00:03:31]** I really like that because I know exactly what the bot does. By the way, the prompt and the full code are in our Discord in the free resources channel.

**[00:03:41]** Links in the description. Just grab it and play around with it. And if you want me to try the same thing with ChatGPT or Grok next, just drop the name in the comments.

**[00:03:51]** All right, let's watch it run. The bot is already sitting in the strategy [music] editor, so I just put it on NQ 5 minute chart and let it go.

**[00:04:01]** So here's a long. Delta's positive, we're above VWAP and you can see the stacked imbalances right here in the footprint.

**[00:04:09]** And there's the target. And here's a short, same idea, just flipped. Every single trade follows the rules exactly like I wrote them.

**[00:04:17]** No guessing, no emotions, just the rules. Now, here's the cool part. You can change the bot just by talking to it.

**[00:04:27]** Claude actually asked me if I want a filter for the trading hours. So I said, yes, only trade between 9:45 and 11:30 New York time, close anything that's still open at 11:30 and skip the trade when price is within 30 ticks of VWAP.

**[00:04:48]** And before it changed anything, it first checked if the platform runs on New York or Chicago time, because if you get that wrong, your whole window is off by an hour.

**[00:04:58]** Then it added the time window and the VWAP filter, saved it as version two and showed me the full code.

**[00:05:04]** And every number is an input. So the stop, the target, the hours, the imbalance ratio, you can change all of it in the settings without touching a single line of code.

**[00:05:17]** And that's what I love about this. The AI writes the code, you bring the ideas. And again, this strategy is just an example.

**[00:05:25]** You can do the exact same thing with whatever you trade. If you want to build bots like this in capital charts, we're launching soon.

**[00:05:35]** Jump on the waitlist and you get in three days before everyone else plus a 10-day free trial.

**[00:05:41]** Links in the description. So can Claude write a trading bot? Yeah, it can. And way faster than I expected.

**[00:05:49]** A few minutes and I went from three rules in plain English to a bot that checks itself, runs and trades on its own.

**[00:05:56]** If you try this yourself, here are three tips. First, be specific. Rules, numbers, stop and target. The detail you give, the better your bot.

**[00:06:07]** That's exactly why the prompt in our Discord is so detailed. Second, always let the AI check its own code, like you just saw.

**[00:06:15]** And third, test your bot properly before you ever go live and start small. And just so it's said, this isn't financial advice.

**[00:06:23]** It's just how I do it. Like I said, the full prompt and the code are free in our Discord.

**[00:06:31]** Links down below. The waitlist is down there too. And if you want to see Claude against ChatGPT against Grok, subscribe so you don't miss it. See you in the next one.


## Full plain text

This bot is trading on its own right now, [music] and I didn't write a single line of it. Claude did. I just gave it three order flow rules in normal English, and it built a bot that reads the footprint and takes its own trades. In this video, I'll show you exactly how, step by step. And the strategy you'll see here is just an example. You can do this with pretty much any strategy [music] you trade. The full prompt and the code are free in our Discord. [music] So let's go. Quick thing first. I'm using Claude in this video, but you can use whatever AI you want. Chat GPT, Grok, Gemini, doesn't really matter. The steps are the same. For the charts, I'm using Capital Charts. That's our own platform, but you can do this in pretty much any software. The reason I use it here is that Claude can plug right into it, so it can read the script manual, check the code, and run a back test without me copying stuff back and forth. Quick tip before we start. If you just type make me a profitable bot, the AI has nothing to work with. It needs clear rules, so that's what I gave Claude. Three of them. Let me quickly walk you through them. Rule one is Delta. In every candle, some contracts get bought at the ask and some get sold at the bid. Delta is just buyers minus sellers, so if it's positive, the buyers were pushing harder in that candle. That's really all it is. Rule two is VWAP. That's the volume weighted average price for the day. You can think of it as the average price everybody paid today. If we're above it, buyers are in control. If we're below it, it's the sellers. And rule three, my favorite, stacked imbalances. In the footprint, you see at every price how much got bought and how much got sold. When buyers beat sellers 3 to 1 at a price, that's an imbalance. And when three or more of those sit right on top of each other, somebody is really leaning on the market. So the plan is simple. We only go long when all three agree. Positive delta, price above VWAP, and at least three stacked buy imbalances. Shorts are the same thing, just the other way around. Okay, so this is the prompt. And yeah, it's pretty detailed. That's on purpose. I built it specifically for Capital Charts. First, it tells Claude to read the script manual, so it only uses functions that actually exist. Then come the three rules, the risk, one contract, 20 ticks stop, 40 ticks target. And at the end, check the script, run a quick backtest, and save it. You'll find this exact prompt in our Discord, so you can just copy it and use it for your own strategy. And look at this. Claude reads the manual and writes the bot. The checker finds one small thing, a name that's reserved in the script language. So Claude just renames it, checks again, and now it passes with zero errors. Then it saves the bot straight into my strategy editor. And at the end, it tells me what it decided on its own. Like it enters on the next candle and it never adds to a trade that's already open. I really like that because I know exactly what the bot does. By the way, the prompt and the full code are in our Discord in the free resources channel. Links in the description. Just grab it and play around with it. And if you want me to try the same thing with ChatGPT or Grok next, just drop the name in the comments. All right, let's watch it run. The bot is already sitting in the strategy [music] editor, so I just put it on NQ 5 minute chart and let it go. So here's a long. Delta's positive, we're above VWAP and you can see the stacked imbalances right here in the footprint. And there's the target. And here's a short, same idea, just flipped. Every single trade follows the rules exactly like I wrote them. No guessing, no emotions, just the rules. Now, here's the cool part. You can change the bot just by talking to it. Claude actually asked me if I want a filter for the trading hours. So I said, yes, only trade between 9:45 and 11:30 New York time, close anything that's still open at 11:30 and skip the trade when price is within 30 ticks of VWAP. And before it changed anything, it first checked if the platform runs on New York or Chicago time, because if you get that wrong, your whole window is off by an hour. Then it added the time window and the VWAP filter, saved it as version two and showed me the full code. And every number is an input. So the stop, the target, the hours, the imbalance ratio, you can change all of it in the settings without touching a single line of code. And that's what I love about this. The AI writes the code, you bring the ideas. And again, this strategy is just an example. You can do the exact same thing with whatever you trade. If you want to build bots like this in capital charts, we're launching soon. Jump on the waitlist and you get in three days before everyone else plus a 10-day free trial. Links in the description. So can Claude write a trading bot? Yeah, it can. And way faster than I expected. A few minutes and I went from three rules in plain English to a bot that checks itself, runs and trades on its own. If you try this yourself, here are three tips. First, be specific. Rules, numbers, stop and target. The detail you give, the better your bot. That's exactly why the prompt in our Discord is so detailed. Second, always let the AI check its own code, like you just saw. And third, test your bot properly before you ever go live and start small. And just so it's said, this isn't financial advice. It's just how I do it. Like I said, the full prompt and the code are free in our Discord. Links down below. The waitlist is down there too. And if you want to see Claude against ChatGPT against Grok, subscribe so you don't miss it. See you in the next one.
