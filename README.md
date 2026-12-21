# Social Network for Travelers — System Design

## Homework 1

## Functional Requirements
- публикация постов из путешествий с фотографиями, небольшим описанием и привязкой к конкретному месту путешествия;
- оценка и комментарии постов других путешественников;
- подписка на других путешественников, чтобы следить за их активностью;
- поиск популярных мест для путешествий и просмотр постов с этих мест;
- просмотр ленты других путешественников и ленты пользователя, основанной на подписках в обратном хронологическом порядке;
## Non-functional Requirements
- 10,000,000 DAU
- Geographic coverage: CIS countries only
- Availability: 99.9%
- Supported platforms: mobile and web
- Data retention: unlimited
## Load Estimation
#### creation post
RPS = 10,000,000 * 30 actions * 0,8 procent / 86,000 = 3K RPS for read
RPS = 10,000,000 * 5 actions * 0,2 procent  / 86,000= 100 RPS for write

trafic post = 100 * 10MB = 1GB in sec
in day 100,000 GB -> 100 TB
in year 365 * 100TB -> 37 PB 
with replication 37 * 3 = 100PB
### Assumptions
- 20% of daily active users create posts.
- 80% of daily active users only read posts.
- Each author publishes an average of 5 posts per day.
- Each active user reads an average of 30 posts per day.
- Average post size: 10 MB.

