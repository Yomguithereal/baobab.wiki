If you have been a developer for a few years you have to start changing your mindset a bit when working with Baobab. The reason is that the state in traditional web applications was based on database entries. You typically have **collections** and **models**, which many frameworks and libraries today base themselves upon. 

When working with Baobab though you just have arrays and objects, and **they do not reflect what is in your database, they reflect how your UI is built**. So much like how backend developers plan how they are going to organize data in a database, you have to plan how to organize your state in a Baobab tree. Backend developers organize data to optimize writing and reading, you organize state for accessibility and scalability in the UI.

