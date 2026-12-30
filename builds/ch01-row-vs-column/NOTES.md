# Ch 1 build — row store vs column store

## NOTE TO SELF

I decided to stop doing the built because it was taking too much time and I didn't really know much about database storage mechanisms to design a good experiment. I may come back to this later on, but for now, I will just read the book and take notes. The next steps are to get AI to review this file and give feedback on the design.

### Action items

This list is based on `NOTES.md` as I last read it, in the order I'd do it.

### 1. Quick checks that could change the design

- [ ] Time `SELECT 1` in both stores to test the "fixed cost is negligible" assumption.
- [ ] Find out why DuckDB skips the three-column index, then choose a key that both stores will use. Confirm with each store's query plan.
- [ ] Check that the key you choose is unique in the January data.

### 2. Finish the design in `NOTES.md`

- [ ] **Columns:** Name the exact columns for 1, 10, 50, and all. Consider how full each one is and where it sits in the row. Use one label, either "all" or "all numeric".
- [ ] **Queries:** Write the SQL for both query types, including the aggregate.
- [ ] **Loading:** Write the steps, including how empty cells become NULL and how you'll avoid another 10-hour load.
- [ ] **Timing:** Your timer covers running the query and reading the results. Decide how to measure the driver's cost per column.
- [ ] **Sampling:** Say whether both stores and all column counts use the same point-query keys, and whether you shuffle single queries or blocks.
- [ ] **Warm cache:** Decide how you'll confirm that timed runs don't touch the disk.

### 3. Rewrite the analysis plan

- [ ] Replace the `if/else` chain with the four steps: validity, calculations, trend, size.
- [ ] Predict whether each store's raw time stays flat or climbs as columns increase, for both query types.
- [ ] Add the _cause, shift or bend, follow-up test_ table for compression, vectorization, fixed cost, driver cost per column, and index lookup.

### 4. Small corrections

- [ ] Line 39: change ~197x to ~10x for 10 columns.
- [ ] Line 65: move "Keys are selected randomly" to the point-query line above it.
- [ ] Line 70: finish or cut the sentence ending "rarely done since."

### 5. Build and run

- [ ] Write the loader, then run your data checks before timing anything.
- [ ] Write the timing code, run the experiment, and apply the analysis plan as written.
- [ ] Record the results and where you got stuck in `NOTES.md`, then tick the Build box in `PROGRESS.md`.

**Start with the DuckDB index**, because it affects the key, the table definition, and the point-query SQL. Send me the design again when sections 2 and 3 are done, before you write the timing code.

## Instructions

Same dataset, two architectures: run one analytical query workload against a row store (SQLite) and a column store (DuckDB). Measure the gap. Instruments the chapter's operational-vs-analytical divide directly.

Timebox: 3.0h hard stop. Unpolished is correct.

## Question

What is the gap in query execution time between a row store and a column store for both a point query and an analytical query?

## Hypothesis

Assumptions:

- Queries are ran with a warm cache, so all data is read from memory instead of disk.
- Tables have an index on the primary key, which includes the date, serial number, and model columns, so point queries can efficiently find rows by primary key.
  - Feedback: DuckDB uses a sequential scan instead of an index scan on a three-column primary key index.
  - Todo: Check why DuckDB doesn't use an index scan

When performing a point query that reads all columns, the row store will have a significantly smaller execution time than the column store. This is because the row store only has to do one read from the table to get the full row, while the column store has to do one read per column in the table to get the full row.

When performing an analytical query that reads one column, the column store will have a significantly smaller execution time than the row store. This is because the column store only has to read a single column from every row in the table, while the row store has to read every column from every row in the table.

## Predictions

Assumptions:

- Columns have equal width.
- Column store does not compress columns.
- Both the row store and column store have equal query execution time per unit data read from memory.
- Fixed cost per query is negligible.
  - TODO: Measure if this is true by timing the query `SELECT 1` in both stores.
- Index lookup cost is negligible.

| Query      | 1 column                   | 10 columns                 | 50 columns                 | All numeric columns        | Wrong if                                   |
| ---------- | -------------------------- | -------------------------- | -------------------------- | -------------------------- | ------------------------------------------ |
| Point      | About equal (less than 2x) | Row store ~10 faster       | Row store ~50x faster      | Row store ~197x faster     | The gap doesn't grow as columns increase   |
| Analytical | Column store ~197x faster  | Column store ~19.7x faster | Column store ~3.94x faster | About equal (less than 2x) | The gap doesn't shrink as columns increase |

For point queries, the ratio between row store speed to column store speed is approximately the number of columns in the query.
For analytical queries, the ratio between column store speed to row store speed is approximately the number of columns in the query divided by the number of columns in the table.

- Feedback: Some columns are completely empty, and others are half full
- TODO: Identify the fullness of the numerical columns and identify the 10 and 50 columns to use.

## Variables

Independent variables:

- Query type: point, analytical.
- Number of columns: one, 10, 50, all.
- Store: row store, column store.

Dependent variables:

- Ratio of query execution time between stores.

Controlled variables:

- Dataset: "2026 Data, Q1" from Backblaze Drive Stats data set. Only use January data so that it fits entirely in memory.
- Key: (date, serial_number, model)
- Number of threads: one.
- Machine: Apple M2 Pro Chip, 16 GB RAM. Close other apps and run everything in one time window.
- Warmup the memory cache before taking samples.
- Take 11000 samples of point queries per column count per store. Take the median.
- Take 11 samples of analytical queries per column count per store. Take the median. Keys are selected randomly.
- Sample order: Run the experiment in rounds, and shuffle the order of each sample each round. Use a fixed random seed so ordering can be reproduced.

Uncontrolled variables:

- Compression: If the column store still outperforms the row store for an analytical query with all columns, then this may be due to the column store using compression to shrink the physical size of the table. This can easily be disabled, but is rarely done since.
- Vectorization: If the column store still outperforms the row store for an analytical query with all columns, then this may be due to vectorized processing speeding up query execution for the column store. This cannot easily be disabled.

## Procedure

Data checks:

- Check that all-NULL columns are treated the same in both stores.
- Check that all CSV empty cells are inserted as NULL values in both stores.
- Check that each column's non-empty count in both stores matches the CSV.
- Check that the full data set can be loaded into memory.
- Check that both stores hold the same values.
- Check that repeating the full experiment results in less than a 5% difference between old and new medians.

Data loading:

- TODO: Define the steps for loading the data from the CSV into both stores.

Query execution timing:

- Use Go's built-in time library to time each query's execution with sub-millisecond precision. The Go code adds a fixed cost for each timed query execution.
  - Todo: Check that fixed cost is negligible

```go
	// 1. Start the timer
	start := time.Now()

	// 2. Execute the query
	rows, err := db.Query("SELECT SUM(i) FROM numbers WHERE i % 2 = 0;")
	if err != nil {
		log.Fatal(err)
	}
	defer rows.Close()

	// 3. Consume the rows (crucial for accurate timing)
	var sum int64
	for rows.Next() {
		if err := rows.Scan(&sum); err != nil {
			log.Fatal(err)
		}
	}
	if err := rows.Err(); err != nil {
		log.Fatal(err)
	}

	// 4. Calculate elapsed time
	elapsed := time.Since(start)

```

Queries:

- TODO: Defined the point and analytical queries based on the chose query columns

Round:

- Each round contains 1000 runs of each point query with distinct keys, and 1 run of each analytical query.

1. Using a fixed random seed, shuffle the order of the queries.
2. Execute each query and time each query's execution.

Sampling:

1. Close any existing database connections.
2. Open two new database connections, one for the row store, and another for the column store.
3. Warm up the cache by running one round.
4. Collect results by running 11 rounds.

## Analysis plan

For each query type, identify the gap between both stores for both a single column query and an all columns query.

If the results are within 2x of the predictions, then the results support the hypothesis.

Else, if the gap stays flat as the number of columns increases, then there is another factor that impacts the gap more significantly than the number of reads, but was kept controlled.

Else, if the gap shrinks as predicted but never reaches within 2x, then there is another factor that impacts the gap less significantly than the number of reads.

Else, if the results follow the opposite shape than the predictions, then there is another factor that impacts the gap more significantly than the number of reads, and changes as the number of columns changes.
