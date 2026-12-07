---
title: "NBA Box Score Analysis: November 2, 2026"
format: html
---

# I am interested in scraping this NBA box score from November 2, 2026 from the Sports Blaze website. It lists every player on every team that was listed on the roster at that time, with their points, rebounds, assists, and other statistical data that  you see on a typical box score.



# First we need to read in the website to scrape, then we can get into analyzing.

```{python}
import requests
```


```{python}
link = "https://cache.sportsblaze.com/boxscores/nba/2026-11-02"
nba = requests.get(link).json()
nba
```

# Let's see what the data consists of.

```{python}
events = nba["events"]
len(events)
events[0].keys()
```

# The important dict_keys that I am most interestd in here are teams, scors, statistics, and players.

# Clean a little bit first, here I am going to separate both the games themselves apart from the players. 

```{python}
import re

games = []  
players = []  

for game in events:
    away_team = game["teams"]["away"]["name"]
    home_team = game["teams"]["home"]["name"]
    away_score = game["scores"]["total"]["away"]
    home_score = game["scores"]["total"]["home"]
    
    match = re.match(r"(\d{4})-(\d{2})-(\d{2})T(\d{2})", game["date"])
    if match:
        year, month, day, hour = match.groups()
    else:
         year, month, day, hour = "?", "?", "?", "0"

    games.append({
        "away": away_team, "home": home_team,
        "away_score": away_score, "home_score": home_score,
        "utc_date": f"{year}-{month}-{day}"
    })

    for side in ["away", "home"]:
        if side == "away":
            team_name = away_team
        else:
            team_name = home_team
        for player in game["players"][side]:
            if player["played"] == False:
                continue
            stats = player["statistics"]["total"]
            players.append({
                "name": player["name"],
                "team": team_name,
                "points": stats["points"],
                "rebounds": stats["rebounds"],
                "assists": stats["assists"],
            })
```

```{python}
len(games)
```

```{python}
len(players)
```


# First thing I want to find is what players scored the most points on November 2.

```{python}
def get_points(player):
    return player["points"]
sorted_players = sorted(players, key=get_points, reverse=True)
top_5 = sorted_players[:5]
```

```{python}
top_5
```


# Shai Gilgeous-Alexander scored the most points with 43, followed by Luka Doncic with 42, Ty Jerome with 40, Jamal Murray with 35, and Nicheil Alexander-Walker with 34. 


# Now I am curious to see if home teams won more or away teams won more on this day. 

```{python}
home_wins = 0
away_wins = 0
for g in games:
    if g["home_score"] > g["away_score"]:
        home_wins += 1
    else:
        away_wins += 1
```

```{python}
home_wins
```

```{python}
away_wins
```

# We see the home teams won 7 games while the away teams won 8. This is a bit of a outlier compared to the NBA average, as home teams typically win over 50% of the time.


# I am curious now to see what games were close and exciting and what games were blowouts. 

```{python}
closest = games[0]
biggest = games[0]
for g in games:
    margin = abs(g["home_score"] - g["away_score"])
    if margin < abs(closest["home_score"] - closest["away_score"]):
        closest = g
    if margin > abs(biggest["home_score"] - biggest["away_score"]):
        biggest = g
```


```{python}
closest
```

# The closest game on November 2 was between the Pelicans and the Grizzlies, with a 1 point margin score of 135-134.

```{python}
biggest
```

# The biggest blowout was between the Pistons and the Hornets, with a score of 124-91, a 33 point margin.


# Now I want to find the players who had the best performances, so I am going to find all of the players who had at least a double double.

```{python}
for p in players:
    stat_line = f'{p["points"]} {p["rebounds"]} {p["assists"]}' 
    ten = re.findall(r"\b\d{2,}\b", stat_line)
    if len(ten) >= 2:
        print(p["name"], stat_line)
```

# There were 21 double doubles scored on November 2, with Luka Doncic scoring the highest double double with 42 points and 13 rebounds. 