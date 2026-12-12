+++
draft = false
title = "Supermartingales"
subtitle = "and why life has to be unfair."
date = 2026-09-30
+++

The Doomsday clock now sits at 89 seconds to midnight, and the recent wave of AI developments has shaved off at least one more. I promised myself this would be my last post on the subject, and I intend to keep that promise, but the occasion demands one more entry.

I will start with some technical grounding. For all times $s \leq t$, a **supermartingale** is a stochastic process satisfying the following property.
$$\mathbb{E}[X_t \mid \{X_{\tau}\}_{\tau \leq s}] \leq X_s$$
Intuitively, the expected future state of the process is no greater than its present state, so things tend to get worse over time, or at best stay the same. A martingale is the fair version of this, wherein the expected future equals the present value. You might be asking why I am talking about this, other than some inane connection to me being a probabilist.

About a month ago, a preprint claiming a solution to the Navier-Stokes existence and smoothness problem, one of the seven Millennium Prize Problems, began circulating, with the authors crediting a significant portion of the proof search to an AI system. The mathematical community's reaction was, to put it charitably, uneven. Some saw it as the dawn of a new era (Math 2.0), while others reacted with what I can only describe as existential fury. If a machine can crack Navier-Stokes, what exactly are we doing here?

I think this emotion is revealing, as the anger is not really about the proof: nobody is upset that Navier-Stokes might be solved, that would be wonderful and most likely useless since we have numerically solved Navier-Stokes reliably to run most of modern aeronautics on it for decades alread. The anger is about *credit*, and credit is only precious if you have decided that mathematics is fundamentally a competition for it. If we follow that logic, then it must be that if your identity is tied to being the one who produces the result, then your expected future self-worth (conditioned on AI getting strictly better) is itself a supermartingale, and can only go down. 

This framing, once again, contains a hidden assumption I argued against in my last post: that a mathematician's value is their output. If we instead reject that premise, then the question is no longer "did a human prove it?" but "do we now understand it?" It seems to me that older mathematicians have forgotten the slow, personal, and often maddening process of internalizing *why* something is true, which is not something a model can do for you. 

The honest conclusion I keep arriving at in the AI discourse is that it is just another occasionally useful, occasionally impressive tool, but never a threat to the thing I actually care about mathematics for. More broadly, life also retains this supermartingale property from the original point of view I mentioned. Things tend not to improve on their own by way of entropy wins, an example of which being Millennium problems getting solved by machines. The process is unfair by construction, and no amount of productivity changes that. 

But this is precisely why the premise that our worth is our output is so dangerous. If the game is rigged, optimizing your score is a losing strategy from the start. The optional stopping theorem tells us that a supermartingale stopped at the right time has a perfectly controlled expected value. I think then that the only honest response to all of this is not to beat the unfairness, but to choose deliberately when to stop letting it be the thing you measure yourself by. Once you accept that the game is rigged, you are free to play it for the right reasons.