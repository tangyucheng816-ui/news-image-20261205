# news-image-20261205

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/tangyucheng816-ui/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/tangyucheng816-ui/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

This entry sums up 5 December 2026 world news in a single newspaper front page. The lead is F-16 DOWN IN HORMUZ — a US F-16 crashed near the Strait of Hormuz on Friday and its pilot was rescued by a US drone boat off the coast of Oman — with Papua riots killing 62, about 30 workers held hostage at the Reko Diq mine in Balochistan, a Fujian tunnel fire killing 26, and a Russian missile hitting a Kyiv shopping mall, plus a ticker carrying the North London derby.

## What's on the page

The lead is F-16 DOWN IN HORMUZ: a US F-16 fighter jet crashed near the Strait of Hormuz on Friday, President Trump confirmed, and the pilot was rescued by a US drone boat off the coast of Oman. Iran claimed the jet was brought down by friendly fire; the cause of the crash has not been confirmed. The stat strip reads 30 hostages at Reko Diq, 26 killed in the Fujian tunnel fire, $42,000 (Bitcoin), 62 dead in Papua and 4 killed in Kyiv. The stories below the strip are the Papua riots (62 dead, Wamena worst with 39), the Reko Diq mine attack in Balochistan, the Fujian tunnel fire, the Kyiv mall strike, the blast that killed 5 at Russia's Sarov nuclear research centre, US forces destroying a second Iranian sea drone in the Strait of Hormuz, the Abu Dhabi talks ending with no breakthrough, Ebola topping 12,500 cases, US measles near 7,000, Christine Lagarde elected chair of the World Economic Forum, and Bitcoin falling to $42,000.

## How the image was made

The front page was laid out as a single HTML page (serif headlines, a five-number stat strip, stories in two columns, a ticker along the foot) and rendered to a 1024×1024 PNG with a headless browser screenshot. The morning edition led with the Papua riots; the evening edition was rebuilt after the F-16 crash and the other big stories broke, and every fact on the page was checked against live news sources on the evening of 5 December 2026 before the image was frozen. The program itself does not draw anything: it ships the finished image and copies it to /output, so every run writes identical bytes.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=n6px1fh7&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205) · AI agents build software for cash rewards</sub>
