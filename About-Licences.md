guidelines for selecting a open source license

I've cherry picked recipients for this mail, since it looks like cpg mail list may have people from CS initiative.

I'm not a professional.

# This should be further edited: 

general guidelines
1. if you are forking and customizing something that is already licensed, stay to that one.
  a. if the library you are using is under GPL, you should generally stick to it. weather static or dynamic linking
  b. although there are ways to go around with it 
  c. LGPL means you don't need to if your using the library dynamically

2. discuss. 
if no one can decide proceed to 3. EACH PROJECT/REPOSITORY should be considered separately.

3. when possible use GPL v3.
The code will not be something that everyone will use, since it has
a relatively narrow application domain, and don't want to add any reason to be hidden and utilized.
The concern when going for profit, I will share my standpoint that the city science projects and relations with cities
are more like services, or consulting (Noyman, 2017) rather selling the direct code. Moreover, GPL seems better
if we want to build a community starting small and later expand. (Bonsen, 2018)

4. if 3. does not apply use Apache 2.0
  where it has extra protection than MIT (and more words) by Patents.
  This is generally for pesky submarine patents, where there is intent to publicize and sue you ('troll') after
  people using that code which was initially claimed to be OSS.
  The entity will loose copyright right before the event of any litigation.

as usual, this is not the final draft, it's main purpose is to move forward, and
go back to work.

footnote: recap about licenses and concepts
In a nut shell, we have two diverging paths.

copyleft (aggresivly opensource) : ex GPL
- sticky license
- cannot hide it, sell it.
- may bite you back when you want to go for profit

permissive (open without ties): ex MIT, Apache 2.0
- broadly open.
- Apple, or potential collaboration cities, alumni may hide it, sell it, without permission
- OK if you do startup in the future
- "sit back, relax and see what happens" approach.