---
title: selection and biases
categories:
  - non-fiction
description: some statistical problems for standardised selection processes.
date: 2026-12-27T12:30:00.000Z
---
Presume a selection process `P`, and a scoring metric `s`. Being selected by this process qualifies you for position `q` at a company, or a college, or a committee. When we use this process, we assume that `s` is a meaningful proxy of measuring performance at `q`.

However, the person has not begun performing at `q`. Thus our capability of predicting performance at `q` is quite limited. This is not just a mathematical case, but also a practical uncertainty. Failure of this proxy has one of two consequences:

False Positive - someone unqualified is admitted into `q`.

False Negative - someone qualified is rejected from this position.

While false positives will be observed, false negatives are quite rare. Thus, we are at risk of hiring / examination / promotion processes that have high precision but low recall. And even that assumes we have infrastructure to measure false positives and negatives, and act upon any inaccuracies in the evaluation metric.

This statistical risk is yielded from the fact that `P` _has to_ yield a certain number of negatives. Should the number of true negatives be inadequate, more candidates will have to be rejected (while they are negatives in the sense of filtering adequacy, they may not be negatives in the sense of filtering optimality).

 Additionally, this analysis only measures one iteration of `P`. It can happen that the choice of `P` and `s` have side effects that damage the credibility or applicability of the process for future iterations.

## Hiring in software

Consider that you are hiring people for a job position. The position `q` requires say, developing software for television sets. The problem is almost no one has actually developed software for television sets. If they have, it's quite likely they already work for you or one of your competitors.

Thus, you evaluate them on a standard set of algorithm questions. This gives you a metric of quality which you filter on the basis of. You may also add the place where they did their degree from and their grades for this filtration.

A year later you find that this is, evidently, a successful process. 9 out of 10 selected candidates perform quite well at the job. You attribute this to their degree and provenance, and the quality of the interview process. So does your competitor, and your competitor's competitor, and every other company in the industry.

This bias I call the pathology of the process. Insofar as there is any selection, the selector is retroactively convinced of a distribution prior to the picking (that fits into their neat model of quality over a single dimension), and that the process is adequate. The process may be adequate at _selecting_ (disqualifying potential candidates), but that does not make it adequate at _selecting for the correct metric_ (qualifying correct candidates).

## Promotions

Say a person `p` is considered qualified for a managerial position, because they have "proven experience". Only so many people can be chosen to lead a project, and so only a portion of people at the company have led a project before. In these matters there is a chance that the person has gained experience through sheer luck.

This process, notably, is incapable of correcting for errors. Should a merely lucky person be promoted, one comes up post-hoc with many character traits that had qualified them for the position. Further, it gives them power; which shapes more of the company in their shape, and thus making them more aligned with the company's goal. This process may further inequity and resentment within the company.

This can create discontent in other qualified employees. The problem here not necessarily being the unfairness of the selection process as much as its opacity. Thus, one should keep in mind that accuracy of selection is not the only metric to measure such a process. 

All this may sound obvious, but there are non-trivial implications of this fallacy.

## Executive Bias

1 in 100k employees being CEOs or other executives (suppose), does not make then 100k x as qualified as the average person. Nor should they be given 100k x the attention of the average employee. Those who have met many executives will know that the distribution of intelligence between them is not all that different from common folk.

Processes of news, or any other process to measure the company, can only select so many people. Thus, the process that gives the most selection is presumed to be the best selecting process. The executive, also, is the person at most liberty to speak at a company. This should not be misconstrued with them being the only person with a mouth in a company. Yet many conflate company sentiment wholly with the sentiment of one or two executives they happen to hear from.

## Educational Institutes

This fallacy can also be extended to selection processes in education. There exists a metaprocess in awareness of the process (specifically, the systems of tuition, cheating, bribery, so on around a competitive exam). This metaprocess `m` decides who gets access to resources. While `P` measured `s` in a supposedly unbiased way at one point of time (if we look past the flaws), it ends up happening over time that scoring `s` is only dependent on a person's success within metaprocess `m`, decided perhaps by the wealth of their family or their position in society.

The JEE filters students for jobs ranging from Software Engineer to Petrochemical Scientist. If I were asked to design an interview which was a capable selector for both, I would consider this task impossible. Even if we contend that such a process is _necessary_, we should at least be aware that this selection is woefully inadequate.

And thus if the filter to enter an institution `X` is an inadequate metric of qualification, we should be able to admit the degree from institution `X` is also an inadequate metric of qualification. Yet, many of the most prestigious employers are unwilling to rise above this dogma.