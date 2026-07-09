# Chapter 10: Aggregating and Visualizing Statistics Using MongoDB and Victory

## Core Idea
Collect view events into MongoDB, then use the aggregation pipeline (`$match`, `$group`, `$project`, `$sort`) to compute per-post statistics on the database side, exposing them via the backend and rendering them with the Victory React charting library.

## Key Concepts
- **Event model**: Mongoose schema with `post` (ref), `session`, `action` (`startView`/`endView`), and `date`.
- **Data aggregation**: Combining/summarizing documents into statistics, done efficiently inside MongoDB via `.aggregate()`.
- **Aggregation pipeline**: An array of stage objects processed in order.
- **Session pairing**: A `startView` and `endView` share a `session` UUID so duration can be derived.
- **Victory**: A React library of modular components for charts and data visualizations.
- **Voronoi container**: Used to position tooltips on line charts (continuous data) where discrete tooltip placement is ambiguous.

## Techniques & Steps
- **Track events**: `trackEvent` service defaults `session = uuidv4()` and `date = Date.now()`; `POST /api/v1/events` validates the post exists then saves and returns the session.
- **Frontend collection**: In `ViewPost`, a `useEffect` (empty deps) fires `startView` after a 1s timeout (debounce accidental views) and `endView` on unmount; session stored via `useMutation` `onSuccess`.
- **Simulate data**: `simulateEvents.js` clears users/posts/events, creates N users and posts, then 10,000 views with random posts and random start/end times within a 30-day window. Use a separate `blog-simulated` DB.
- **Develop aggregations**: Build/test pipelines in the MongoDB VS Code Playground (`use(db)`, `db.getCollection('events').aggregate([...])`) before porting to backend services.
- **Backend services**: `getTotalViews` (uses `countDocuments`), `getDailyViews` (`$match`+`$group`+`$dateTrunc`+`$sort`), `getDailyDurations` (`$project`/`$cond` to split dates → `$group` by session → `$project` day+duration → `$group` `$avg` per day → `$sort`).
- **Visualize**: Map query data into `{ x, y, label }` arrays for `VictoryBar`/`VictoryLine` inside `VictoryChart`.

## Code Examples
```js
// total views per post — playground
db.getCollection('events').aggregate([
  { $match: { action: 'startView' } },
  { $group: { _id: '$post', views: { $count: {} } } },
])
```
- **What it demonstrates**: `$match` to avoid double-counting (startView only) + `$group` by `$post` with `$count`.

```js
// average session duration
{ $project: {
    session: '$session',
    startDate: { $cond: [{ $eq: ['$action', 'startView'] }, '$date', undefined] },
    endDate:   { $cond: [{ $eq: ['$action', 'endView'] },   '$date', undefined] },
} },
{ $group: { _id: '$session', startDate: { $min: '$startDate' }, endDate: { $max: '$endDate' } } },
{ $project: { session: '$_id', duration: { $subtract: ['$endDate', '$startDate'] } } },
```
- **What it demonstrates**: Pairing two action rows per session via `$cond` + `$min`/`$max`, then computing duration with `$subtract`.

```jsx
<VictoryChart domainPadding={16}>
  <VictoryBar
    labelComponent={<VictoryTooltip />}
    data={dailyViews.data?.map((d) => ({
      x: new Date(d._id),
      y: d.views,
      label: `${new Date(d._id).toLocaleDateString()}: ${d.views} views`,
    }))}
  />
</VictoryChart>
```
- **What it demonstrates**: Mapping aggregation results into Victory's `{x, y, label}` data shape.

## Reference Tables / Commands & APIs
- Install: `npm install uuid@9.0.1`, `npm install victory@36.9.1`
- Run sim: `node simulateEvents.js`
- Aggregation operators: `$match`, `$group`, `$project`, `$sort`, `$count`, `$avg`, `$min`, `$max`, `$subtract`, `$dateTrunc`, `$cond`, `$eq`
- Routes: `GET /api/v1/events/totalViews/:postId`, `/dailyViews/:postId`, `/dailyDurations/:postId`
- Victory components: `VictoryChart`, `VictoryBar`, `VictoryLine`, `VictoryTooltip`, `VictoryVoronoiContainer` (with `voronoiDimension='x'`)

## Anti-patterns
- **Counting both actions**: Without `$match: { action: 'startView' }`, every view counts twice.
- **Dropping needed fields in `$project`**: Only listed properties pass to later stages — list everything still needed.
- **Tooltips directly on line charts**: Ambiguous placement; use a Voronoi container instead.

## Key Takeaways
1. Push aggregation into MongoDB — `$match` first keeps pipelines fast at scale.
2. `$dateTrunc` buckets timestamps into days for daily metrics.
3. Use a UUID `session` to correlate paired start/end events.
4. Prototype pipelines in the MongoDB Playground, then port them into service functions nearly verbatim.
5. Victory needs `{x, y}` (often `x: new Date(...)`); it auto-formats axes and dates.

## Connects To
- **Ch 9**: ch10 copies ch9 (same blog app + in-memory test setup).
- **Ch 11**: GraphQL backend can expose this same nested/aggregated data more flexibly than REST.
