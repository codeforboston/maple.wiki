We use [Firestore][firestore] for our application database. It is a NoSQL database that you can think about as "JSON documents in folders". Each document has a path like `/generalCourts/192/...`. Whether a user can access a document is determined by these [security rules][firestore-rules].

You can explore the database from the [Firebase console][console] or from the emulator UI if you [[run the emulator|Full-Stack-Development]].

 <!-- ============== -->

[console]: https://console.firebase.google.com/u/0/project/digital-testimony-dev/firestore
[firestore]: https://firebase.google.com/docs/firestore
[emulator]: http://localhost:3010/firestore/data
[firestore-rules]: https://github.com/codeforboston/maple/blob/main/firestore.rules
