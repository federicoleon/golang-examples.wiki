# How to pass an slice to an SQL IN query

Since you know, at the moment of writing this (25-03-2020) the [SQL driver](https://github.com/go-sql-driver/mysql) is [not handling IN queries](https://github.com/go-sql-driver/mysql/issues/176) in a native way so we still need to handle this by ourselves.

You can find a lot of different libraries and repos that, once you import them, they fix these types of issues by providing a cleaner interface but I'd strongly suggest to avoid importing 3rd party libraries as much as possible since they make your code more complex and, ultimately, you're depending on someone else's implementations to fix a simple issue. As Robert Pike says, "[a little copying is better than a little dependency](https://www.youtube.com/watch?v=PAAkCSZUG1c)"

Let's dig into it:

## First approach - Format the query using fmt.Sprintf (insecure)

```go
const(
    queryGetUsersByCountry = "SELECT * FROM users WHERE country IN('%s');"
)

func getQueryGetUsersByCountries(countries []string) string {
	return fmt.Sprintf(queryGetUsersByCountry, strings.Join(countries, "','"))
}
```

As you can see (and should test), the output of this function will be:

```sql
# countries = {"Argentina"}
SELECT * FROM users WHERE country IN('Argentina');

# countries = {"Argentina", "United States"}
SELECT * FROM users WHERE country IN('Argentina','United States');
```

**IMPORTANT:** If you're dealing with external parameters that could be manipulated then this implementation is highly insecure since it could lead to SQL injection. Be aware of that!

## Second approach - Execute a prepared query (safe)

```go
const(
    queryGetUsersByCountry = "SELECT * FROM users WHERE country IN(%s);"
)

func GetUsers(countries []string) {
    // params is going to hold different placeholders
    params := ""

    // args is going to hold each argument required by stmt.Query()
    args := make([]interface{}, len(countries))

    // populate both params & args using a single for loop:
    for i := 0; i < len(countries); i ++ {
        args[i] = countries[i]
        if i < len(countries)-1 {
            params += "?,"
        } else {
            params += "?"
        }
    }

    query := fmt.Sprintf(queryGetUsersByCountry, params)

    // Once processed, the query should have as many placeholders as countries received in the input array.
    stmt, err := db.Prepare(query)
    if err != nil {
        return
    }
    defer stmt.Close()

    // Now that we have the built statement, we can now use the args slice created before to query as needed.
    rows, err := stmt.Query(args...)
    if err != nil {
        return
    }
    defer rows.Close()

    for rows.Next() {
        // Process each result in here.
    }
}
```

In this case, the query should look like this:

```sql
# countries = {"Argentina"}
SELECT * FROM users WHERE country IN(?);

# countries = {"Argentina", "United States", "Spain"}
SELECT * FROM users WHERE country IN(?,?,?);
```

So it is safe to use prepared statements without risking ourselves to an SQL injection.

## Subscribe to my channel

Make sure you subscribe to my YouTube channel where I constantly upload new tutorials and courses about Golang development, microservices, infrastructure and more! :)

**https://www.youtube.com/user/fedeleoncba**
