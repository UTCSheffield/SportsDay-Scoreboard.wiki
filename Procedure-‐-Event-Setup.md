# Event Setup procedure
In order to prepare for a new event, you should do the following:
1. Obtain a list of events from relevant teacher (Speak to Mr Eggleton/Mr Ahmed for info)
2. Update db/seeds.rb with the list. For any gendered events, put them inside the list with event names, if mixed add it to the bottom of the year list.
3. Gain access to the railway deployment (Speak to eggleton)
4. Change start command to `bin/rails db:reset && bin/rails server and then save
5. Push seed file changes
6. Reset start command to normal (After deploy for step 5 is successful)
7. Success? (Confirm via manual navigation)