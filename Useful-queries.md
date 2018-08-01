# Why OrientDB?
I like OrientDB because it uses SQL & it is quite fast for event insertion. Another nice feature is its ["Live-Query"](https://www.orientdb.com/docs/last/java/Live-Query-Intro.html), which basically do away with constant polling of database. So let's say, for every ProcessCreate inserted, you want to extract the Hash checksums to match against threat feeds, you should do that with Live-Queries.

Analytics is all about asking question & (dis)proving based on evidence in the form of data & observations (rather than ego). So let's start with some basics...

# Which Process is the ROOT node?

`
traverse out('ParentOf') from (select from processcreate where ParentImage = 'System' order by id desc limit 1)
`

The id field is the "inserted" unix timestamp long (number). 

The inner statement basically means give me ONE processcreate event that has ParentImage = 'System'. The outer statement uses [TRAVERSE](https://www.orientdb.com/docs/last/sql/SQL-Traverse.html) out of the relationship class 'ParentOf'. _Note that property (field) names & values are case-sensitive._   