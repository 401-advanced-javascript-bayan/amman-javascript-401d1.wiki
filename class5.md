NoSQL
A “NoSQL” database is based on document storage. For example, rather than have information about a user, their order history, etc in many tables that you have to join together, a Document database puts all of that information into One Record that you can retrieve very quickly, having all of the data you want at your disposal.
NoSQL Data Modeling

When modeling data for a Document, it’s best to start with considering the data you NEED, not the data that’s available. In other words, work backwards. You can create many different documents to shape the data you need for different purposes. You do pay a price to write to multiple documents when related information changes, but the look up speed is worth it.

A Model is a class that's your primary tool for interacting with MongoDB. An instance of a Model is called a Document.
