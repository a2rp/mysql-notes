# Chapter 228 - Search Articles with Full-Text Indexes

| [Previous: Chapter 227 - Design Indexes for Real Queries](./227-design-indexes-for-real-queries.md) | [Next: Chapter 229 - Model Places with Spatial Data](./229-model-places-with-spatial-data.md) |

**Course section:** Database design and operations
**Prerequisites:** TEXT columns, indexes, and filtering with WHERE
**Core idea:** A FULLTEXT index supports word-oriented searches across text columns. Use it for document-like content rather than replacing ordinary exact-match or prefix lookups.

## When full-text search helps

`LIKE '%word%'` can be useful for a small data set, but it is not the same as a search index designed to find words and rank matching documents. A FULLTEXT index is useful for articles, product descriptions, documentation, and other text collections.

Full-text indexes support selected character text types such as CHAR, VARCHAR, and TEXT, and are available with supported engines such as InnoDB and MyISAM. Check your server and table engine.

## Create a full-text index

~~~sql
CREATE TABLE articles (
  article_id INT PRIMARY KEY,
  title VARCHAR(180) NOT NULL,
  body TEXT NOT NULL,
  FULLTEXT INDEX ft_articles_title_body (title, body)
) ENGINE=InnoDB;
~~~

Or add one to an existing supported table:

~~~sql
CREATE FULLTEXT INDEX ft_articles_title_body
ON articles (title, body);
~~~

The columns listed in a MATCH expression should correspond to a FULLTEXT index on those columns.

## Natural-language search

Natural-language mode treats the search text like ordinary words. MATCH returns a relevance score that can be used to sort results.

~~~sql
SELECT
  article_id,
  title,
  MATCH(title, body) AGAINST ('database indexing' IN NATURAL LANGUAGE MODE) AS relevance
FROM articles
WHERE MATCH(title, body) AGAINST ('database indexing' IN NATURAL LANGUAGE MODE)
ORDER BY relevance DESC;
~~~

If no mode is written, the default full-text search mode is natural language. The explicit form is easier for a learner to recognize.

## Boolean search operators

Boolean mode supports a small search language. Common operators include:

- `+word` means the word is required.
- `-word` means the word must not appear.
- `word*` searches for words beginning with that prefix.
- A bare word is optional and can affect relevance.

~~~sql
SELECT article_id, title
FROM articles
WHERE MATCH(title, body)
      AGAINST ('+database -legacy' IN BOOLEAN MODE);
~~~

Search syntax and supported operators depend on the full-text parser and server version. Treat user-entered boolean syntax carefully: validate what the application allows and use parameterized queries for values.

Prefix example:

~~~sql
SELECT article_id, title
FROM articles
WHERE MATCH(title, body)
      AGAINST ('index*' IN BOOLEAN MODE);
~~~

## Search a single indexed column

If the index covers only `body`, use the same column in MATCH:

~~~sql
CREATE FULLTEXT INDEX ft_articles_body ON articles (body);

SELECT article_id, title
FROM articles
WHERE MATCH(body) AGAINST ('query planning' IN NATURAL LANGUAGE MODE);
~~~

Full-text matching is not a general substitute for equality, LIKE prefix matching, or a regular expression. Pick the search method that fits the user experience.

## Understand stopwords and token sizes

Full-text search may ignore common words (stopwords) and words that are below configured token-size limits. Therefore, a very short or common search term may return no rows even if those characters appear in the text.

~~~sql
SELECT article_id, title
FROM articles
WHERE MATCH(title, body)
      AGAINST ('the a in' IN NATURAL LANGUAGE MODE);
~~~

An empty result for common words does not necessarily mean the index is broken. Test with representative content and terms, and learn which parser and server settings apply before changing index configuration.

## Add relevance to a search page

~~~sql
SELECT
  article_id,
  title,
  MATCH(title, body) AGAINST ('safe database backup') AS score
FROM articles
WHERE MATCH(title, body) AGAINST ('safe database backup')
ORDER BY score DESC, article_id;
~~~

The score is useful for ordering matches, but it is not a universal measure of truth or quality. The same term can have different relevance as the indexed content changes.

## Inspect and maintain the index

~~~sql
SHOW INDEX FROM articles;
~~~

When rows are inserted or text is updated, the full-text index must be maintained. Large text collections may need deliberate index-build and rebuild planning.

Remove the index if it is no longer needed:

~~~sql
DROP INDEX ft_articles_title_body ON articles;
~~~

## Worked example: search a help center

~~~sql
CREATE TABLE help_pages (
  page_id INT PRIMARY KEY,
  heading VARCHAR(160) NOT NULL,
  content MEDIUMTEXT NOT NULL,
  FULLTEXT INDEX ft_help_heading_content (heading, content)
) ENGINE=InnoDB;

SELECT
  page_id,
  heading,
  MATCH(heading, content) AGAINST ('reset account password') AS score
FROM help_pages
WHERE MATCH(heading, content)
      AGAINST ('reset account password' IN NATURAL LANGUAGE MODE)
ORDER BY score DESC;
~~~

## Common mistakes

- Creating a FULLTEXT index and then using a different set of columns in MATCH.
- Expecting stopwords or very short tokens to behave like ordinary substring matches.
- Assuming relevance values are a universal quality score.
- Using full-text search for a simple unique ID lookup.
- Forgetting that FULLTEXT indexes consume resources and must be updated as data changes.

## Quick questions with answers

1. **What type of search is FULLTEXT designed for?**
   Word-oriented search over document-like text.

2. **Which function pair performs a full-text search?**
   `MATCH(columns) AGAINST(search_text)`.

3. **What does `+term` mean in boolean mode?**
   The term is required in a matching row.

4. **Why might a common word not return results?**
   It may be excluded as a stopword or affected by the full-text configuration.

5. **Can FULLTEXT replace every LIKE query?**
   No. It has different word and relevance behavior; choose based on the search requirement.

## Exercises with solutions

### Exercise 1: create a search index

Add a FULLTEXT index to the `name` and `description` columns of an InnoDB `products` table.

**Solution:**

~~~sql
CREATE FULLTEXT INDEX ft_products_name_description
ON products (name, description);
~~~

### Exercise 2: rank natural-language matches

Search products for `wireless travel`, return the product name and relevance, and sort by relevance descending.

**Solution:**

~~~sql
SELECT
  product_name,
  MATCH(product_name, description)
    AGAINST ('wireless travel' IN NATURAL LANGUAGE MODE) AS relevance
FROM products
WHERE MATCH(product_name, description)
      AGAINST ('wireless travel' IN NATURAL LANGUAGE MODE)
ORDER BY relevance DESC;
~~~

### Exercise 3: explain a boolean filter

What does `'+mysql -legacy'` request in boolean mode?

**Solution:** Matching rows must contain `mysql` and must not contain `legacy` in the indexed text.

## Coding challenge: searchable knowledge base

Create a knowledge base table with a title and article body, add a full-text index, then return the top matching articles for a natural-language search.

**Solved solution:**

~~~sql
CREATE TABLE knowledge_base (
  entry_id INT PRIMARY KEY,
  title VARCHAR(180) NOT NULL,
  article_body MEDIUMTEXT NOT NULL,
  FULLTEXT INDEX ft_knowledge_title_body (title, article_body)
) ENGINE=InnoDB;

SELECT
  entry_id,
  title,
  MATCH(title, article_body)
    AGAINST ('restore a database backup' IN NATURAL LANGUAGE MODE) AS score
FROM knowledge_base
WHERE MATCH(title, article_body)
      AGAINST ('restore a database backup' IN NATURAL LANGUAGE MODE)
ORDER BY score DESC, entry_id
LIMIT 10;
~~~

## Key takeaways

- FULLTEXT indexes support word-oriented search over supported text columns.
- Use MATCH and AGAINST with the same indexed column collection.
- Natural-language mode ranks results; boolean mode supports required, excluded, and prefix terms.
- Stopwords, token sizes, parser behavior, and relevance affect results, so test with realistic content.

| [Previous: Chapter 227 - Design Indexes for Real Queries](./227-design-indexes-for-real-queries.md) | [Next: Chapter 229 - Model Places with Spatial Data](./229-model-places-with-spatial-data.md) |
## References

- [Full-text search](https://dev.mysql.com/doc/refman/8.4/en/fulltext-search.html)
