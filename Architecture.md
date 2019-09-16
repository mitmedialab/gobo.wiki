TODO
* ~~Analysis data flow~~
* Web app
* Add new flask commands
* Add new rule/filter

# Analysis Data Flow

The following diagram illustrates the flow of messages and data through the analysis system. Posts are fetched when the users connect their social media accounts to Gobo or when a fetch-posts task is run (we use daily cron jobs).

![](https://github.com/mitmedialab/gobo/blob/master/wiki-assets/analysis-diagram.png)