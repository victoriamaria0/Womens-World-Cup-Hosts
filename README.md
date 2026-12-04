# How Have Host Nations Performed at the Women's World Cup?
*What could that mean for Brazil in 2027?*

📓 **[View the full notebook (Python + SQL)](Womens_World_Cup_Hosts.ipynb)**

## Question
This project identifies whether host nations perform better at the Women's World Cup. It analyses all nine tournaments from 1991 to 2023, comparing hosts' win rates, points per game and how far they progressed with those of other teams, and with their own results at World Cups they did not host. Also, this project explores what these patterns could mean for Brazil, the host of the 2027 Women's World Cup.

## Data
- **Source:** FBref, FIFA Women's World Cup Scores & Fixtures
- **Tournaments:** 9
- **Number of matches:** 348
- **Teams:** 45
- **Host teams:** 8 (10 host appearances, as China PR and the USA each hosted twice)
- **Tools:** Python (pandas, matplotlib), SQL and Google Colab

## Cleaning steps
- Added a Year column to label each tournament before combining.
- Combined nine tournaments into one table.
- Found the real heading row in each file, as some headings had been read as data.
- Removed repeated header rows and empty rows (710 rows → 348 matches).
- Gave repeated column names unique names and dropped empty columns.
- Removed country codes from team names (e.g. "China PR cn" → "China PR").
- Split scores into home and away goals, with penalty shoot-out scores in separate columns.
- Marked each team as host or not, and checked that all 10 hosts were found.
- Kept the original files unchanged as a raw-data backup and saved a clean copy.

## Analysis
The SQL queries:
- **Hosts vs non-hosts:** compares points per game, win % and goal difference for host nations against all other teams.
- **Furthest stage:** shows how far each of the 10 hosts got, from the group stage to winning the final. I created a 'team tournament' view to find each team's furthest stage at every World Cup.
- **Hosts at home vs elsewhere:** compares each host nation's points per game when hosting with its own results at World Cups it did not host. I used a subquery to calculate points for every game.
- **Brazil at every World Cup:** shows Brazil's furthest stage and points per game at each tournament, using a JOIN to combine two views.
- **Brazil 2027 estimate:** adds the average host boost to Brazil's all-time points per game, using CTEs (WITH) to build the query in steps.
- **Charts (Python, matplotlib):** a grouped bar chart comparing each host's points per game at home vs at other World Cups, and a line chart of Brazil's points per game with a 2027 estimate.

## Key findings
- **Hosts vs non-hosts:** Host nations won 60.4% of their games and averaged 1.96 points per game, compared with 41.2% and 1.39 for all other teams. Hosts also had an average goal difference of +0.90 per game, against −0.07 for non-hosts.
- **How far hosts got:** 9 of the 10 hosts reached at least the quarterfinals. The USA won the tournament as hosts in 1999 and finished third in 2003, and Australia finished fourth in 2023. New Zealand (2023) was the only host knocked out in the group stage.
- **Hosts at home vs elsewhere:** 7 of the 8 host countries earned more points per game when hosting than at World Cups they did not host. The biggest boosts came for mid-level teams such as New Zealand (+1.13), France (+0.72) and Canada (+0.60), while strong teams like the USA (+0.18) and Germany (+0.16) improved only slightly. Sweden was the only host to do worse at home (−0.18).
- **Brazil 2027:** Brazil has played at all nine World Cups, averaging 1.84 points per game, with its best results in 2007 (runners-up) and 1999 (third place). Its form has declined since 2011, ending with a group-stage exit in 2023. Adding the average host boost (+0.38) gives an estimate of about 2.21 points per game in 2027, close to its best-ever tournaments. This suggests hosting could help Brazil return to a deep tournament run.

## Charts

![Hosts at home vs elsewhere](host_vs_other_ppg.png)

**Hosts at home vs elsewhere grouped bar chart:** This chart compares each host nation's points per game when hosting the Women's World Cup with its results at World Cups it did not host. The countries are sorted from biggest host boost to smallest, with green for hosting and grey for other World Cups.

![Brazil's road to 2027](brazil_ppg_2027.png)

**Brazil's road to 2027 line chart:** This chart shows Brazil's points per game at every Women's World Cup from 1991 to 2023, with its all-time average shown as a dashed line. The hollow circle shows the 2027 estimate if Brazil gets the average host boost.

## Who could use this?
National federations and coaching staff could use these findings to set realistic goals as hosts. Brazil's football federation, for example, could treat 2027 as a real chance of a deep run, since mid-level hosts tend to get the biggest boost. The findings are also relevant to the Football Associations of England, Scotland, Wales and Northern Ireland, which will co-host the 2035 Women's World Cup. Since strong teams like the USA and Germany only gained a small boost from hosting, England may benefit less than mid-level hosts, while Scotland, Wales and Northern Ireland could see a bigger lift. Countries thinking of bidding for future tournaments could also see hosting as a way to lift a developing team, as New Zealand, Canada and France did. Broadcasters, sponsors and football media could use the findings to set expectations and plan coverage around the host nation.

## Limitations
- **Older tournaments:** The data goes back to 1991, and women's football has changed a lot since then, so older tournaments may be less relevant to how hosts perform today. However, the Women's World Cup has only been held nine times, so using only recent tournaments would leave too few hosts to analyse. I chose to include all nine to keep a large enough sample.
- **Small samples:** Only 10 host appearances exist, and each host played just 3–12 games at its home tournament. This means a few results can change a host's numbers a lot, so the host boost figures should be treated with caution.
- **Team strength changes over time:** A country's results at other World Cups come from different years, squads and coaches. Some of the differences between hosting and not hosting may come from a team being stronger or weaker in that era, not just from hosting.
- **Changing tournament format:** The World Cup grew from 12 teams (1991) to 32 teams (2023). Later tournaments include more developing teams, which may affect points per game and how far teams progress.
- **Penalties counted as draws:** Matches decided by penalty shoot-outs were counted as draws (1 point), even though one team went through.
- **Brazil 2027 is an estimate, not a prediction:** It applies the average host boost to Brazil's record. It does not account for Brazil's current squad, form, coach or the opponents it will face in 2027.

## Next steps
To take this project further, I could:
- Compare the host boost in older tournaments (1991–2007) with recent ones (2011–2023) to see whether home advantage has changed over time.
- Update the analysis after the 2027 World Cup to see how Brazil actually performed against the estimate.
- Extend the analysis to the 2031 (USA, Mexico, Costa Rica and Jamaica) and 2035 (UK) hosts.
