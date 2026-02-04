Our [bill search page][bill search] is built on [Typesense]. We use [a cloud function][be bill search] to sync the bills collection from firestore to typesense. On the frontend we use [React InstantSearch Hooks][react bill search] for the pre-built integration with typesense and [customize the UI][fe bill search].

See [[Production Environments|Production-Environments]] for information on deploying.

# Design

- Run our own instance of Typesense in the cloud using Kubernetes.
- Sync our Firestore documents to Typesense using cloud functions.
- Update the frontend to query the Typesense server.

# Implementation

There are 3 types of cloud functions:

- `checkSearchIndexVersion`: This runs after each deployment. For each collection, a collection name is created with its alias (bills/hearing/testimony) and the hash of its schema. This collection name is used to compare different versions of the schemas in Typesense. If they differ, it triggers a schema upgrade with `scheduleUpgradeIfNeeded` under `functions/src/search/SearchIndexer.ts`. It is triggered using a Pub/Sub topic that we publish to from our Github Actions deployment workflow.
- `upgrade(Bill)SearchIndex`: This upgrades the search index schema for a single collection, such as `bills` or `testimony` by checking for a document creation at `/search/upgrade-(bills)`, similar to scraper batches. It bulk-upserts all documents from the Firestore collection into the new Typesense collection, then updates the alias collection name to point to the new Typesense collection.
- `sync(Bill)ToSearchIndex`: This upserts or deletes an individual document into the current Typesense collection and is triggered on writes to the Firestore collection. It only upserts the document if the indexed fields change.


# Syncing Firestore Documents

Whenever a document changes, we need to upload it to the search service so it can be indexed. We can use Firestore function triggers to respond to document changes. Additionally, we need to backfill the search index initially to pick up the current state of all documents.

Typesense organizes documents into collections, and requires us to specify the structure of each collection in a [schema](https://typesense.org/docs/0.23.1/api/collections.html#with-pre-defined-schema) when we create them. Collection schemas cannot be altered, so when we change the fields we want to search on, we need to update the schema, create a new collection with that schema, and rerun the backfill operation to populate the index. Fortunately, we can use [collection aliases](https://typesense.org/docs/0.23.1/api/collection-alias.html) to provide a consistent name for the frontend to use for the collection, so updating the collection only requires changes on the backend.

A [cloud function automates upgrades][checkSearchIndexVersion]. It is triggered by a pubsub event. We include the hash of the configuration in the collection name, the upgrader compares the configuration to existing collections, backfilling the collection if necessary



[fe bill search]: https://github.com/codeforboston/maple/blob/main/components/search/BillSearch.tsx
[be bill search]: https://github.com/codeforboston/maple/blob/main/functions/src/bills/search.ts#L1
[react bill search]: https://www.algolia.com/doc/api-reference/widgets/react-hooks/
[bill search]: https://mapletestimony.org/bills
[search keys]: https://github.com/codeforboston/maple/blob/main/components/search/common.tsx#L16
[checkSearchIndexVersion]: https://github.com/codeforboston/maple/blob/main/functions/src/search/checkSearchIndexVersion.ts#L10