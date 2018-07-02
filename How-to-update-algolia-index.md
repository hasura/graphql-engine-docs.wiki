**Note:** Algolia index gets updated automatically after each docs deployment

**To explicitly index documents with Algolia**

* Build docs using:

  `ENV=<development | production> make html-images`

* Then update algolia index using:

  `ENV=<development | production> make algolia_index ALGOLIA_APPLICATION_ID=<algolia_app_id> ALGOLIA_ADMIN_KEY=<algolia_admin_key>`

   Replace the `algolia_app_id`, `algolia_admin_key` with the appropriate ENV's keys