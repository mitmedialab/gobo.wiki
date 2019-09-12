Documentation TODOs:
* ~~Diagram of data models~~
* System/Architecture diagram
* Adding keyword and additive rules (maybe commands in general)
* Tech Issues: ESLint, Mastodon for additive rules

# Data Model
[Interactive Diagram](https://dbdiagram.io/d/5d7a97c183427516dc0b9b3d)
![](https://github.com/mitmedialab/gobo/blob/master/wiki-assets/db-diagram.png)

# Custom Rules

Gobo includes built-in rules (e.g. virality, gender) and custom rules that can be configured. These custom rules include:
* Keyword rules: Excluded content that contains any of the keywords
* Additive rules: Includes content from accounts users don't follow already

## Keyword Rules

New keyword rules can be created using the flask CLI, `flask create_keyword_rule`. Run that command without parameters for details.

An example of creating a keyword rule is as follows:
```
flask create_keyword_rule --creator-id 0 --creator-display-name "Gobo" --title "2020 US Election News" --description "Political news can be overwhelming! This hides anything about candidates running for the US 2020 Presidential election." --exclude-terms "Cory Booker, Pete Buttigieg, Julian Castro, John Delaney, Tulsi Gabbard, Kirsten Gillibrand, Kamala Harris, John Hickenlooper, Jay Inslee, Amy Klobuchar, Wayne Messam, Beto O'Rourke, Bernie Sanders, Elizabeth Warren, Bill Weld, Marianne Williamson, Andrew Yang, Donald Trump, President Trump, 2020 Election, 2020 Presidential, 2020 Dems"
```

## Additive Rules

New additive rules can be created using the flask CLI, `flask create_additive_rule`. Run that command without parameters for details.

Once the rule is created, accounts to present content from can be linked to the rule. Run `flask add_additive_rule_link` without parameters for more information.

Gobo has two additive rules: Politics and Tech Perspectives.

TODO: include tech perspectives and politics rule examples
```
flask create_additive_rule --creator-id 0 --creator-display-name "Gobo" --title "Tech Perspectives" --description "Explore the Internet's love-hate relationship with tech." --level-names "Tech Critics,Tech Journalists,Tech Companies" --shareable False --long-description "We figured as Gobo users, you might be interested in the latest tech news. But how is tech being talked about by different people? We believe that tech is political, so we curated a list of source with different perspectives on tech. Gobo lets you add posts from these accounts to your feed, so you can explore the range of opinions on the latest tech news."
```

For reference, they are:

**Politics**

| Name | Link | Level |
|------|------|-------|
|      |      |       |
|      |      |       |
|      |      |       |

**Tech Perspectives**

| Name                     | Link                                | Level |
|--------------------------|-------------------------------------|-------|
| Tech Workers Coalition   | https://twitter.com/techworkersco   | 0     |
| Data & Society           | https://twitter.com/datasociety     | 0     |
| Data for Black Lives     | https://twitter.com/Data4BlackLives | 0     |
| Joy Buolamwini           | https://twitter.com/jovialjoy       | 0     |
| Lilly Irani              | https://twitter.com/gleemie         | 0     |
| Kate Crawford            | https://twitter.com/katecrawford    | 0     |
| Safiya Noble             | https://twitter.com/safiyanoble     | 0     |
| Danah Boyd               | https://twitter.com/zephoria        | 0     |
| Forbes Tech              | https://twitter.com/ForbesTech      | 1     |
| Wall Street Journal Tech | https://twitter.com/WSJTech         | 1     |
| NBC News Tech            | https://twitter.com/NBCNewsTech     | 1     |
| Bloomberg Technology     | https://twitter.com/technology      | 1     |
| Reuters Tech News        | https://twitter.com/ReutersTech     | 1     |

