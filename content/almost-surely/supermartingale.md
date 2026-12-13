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

Earlier this month, a preprint claiming a solution to the Navier-Stokes existence and smoothness problem, one of the seven Millennium Prize Problems, began circulating, with the authors crediting a significant portion of the proof search to an AI system. The mathematical community's reaction was, to put it charitably, uneven. Some saw it as the dawn of a new era (Math 2.0), while others reacted with what I can only describe as existential fury. If a machine can crack Navier-Stokes, what exactly are we doing here?

I think this emotion is revealing, as the anger is not really about the proof. Nobody is upset that Navier-Stokes problem as formulated might be solved, as we have already numerically solved Navier-Stokes decades ago, reliably enough to run most of modern aeronautics on it. The anger is about *credit*, and credit is only precious if you have decided that mathematics is fundamentally a competition for it. If we follow that logic, then it must be that if your identity is tied to being the one who produces the result, then your expected future self-worth (conditioned on AI getting strictly better) is itself a supermartingale, and can only go down. 

Once again, this framing contains a hidden assumption I argued against in my last post, which is that a mathematician's value is their output. If we instead reject that premise, then the question is no longer "did a human prove it?" but "do we now understand it?" It seems to me that older mathematicians have forgotten the slow, personal, and often maddening process of internalizing *why* something is true, which is not something a model can do for you. Instead, the "hustle" culture of quantity or quality has knocked at the doorstep of mathematics.

The honest conclusion I keep arriving at in the AI discourse is that it is just another occasionally useful, occasionally impressive tool, but will never be a threat to the essence I pursue when doing mathematics. More broadly, life also retains this supermartingale property from the original point of view I mentioned. Things tend not to improve on their own by way of entropy, an example of which being Millennium problems getting solved by machines owing to AI companies using academia as the battleground for a proxy war. I don't want to blame the industrial revolution, but it probably wouldn't be that far off from the root cause of all this. In any case, the process is unfair by construction, and no amount of productivity will change that. 

But this is precisely why the premise that our worth is our output is so dangerous. If the game is rigged, optimizing your score is a losing strategy from the start. The optional stopping theorem tells us that a supermartingale stopped at the right time has a perfectly controlled expected value. I think then that the only honest response to this is not to beat the unfairness, but to choose deliberately when to stop letting it be the thing you measure yourself by. 