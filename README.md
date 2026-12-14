# vanilla_expanded
Crusader Kings: Vanilla Expanded is envisioned to be a fleet of mods designed to overhaul and build upon the pre-existing mechanics of Crusader Kings 3.

AI Disclosure: AI will be used to help code. I was really trying to figure out how to deal with the role of AI in the project, but I don't think I can do all this work without it. I have very little time as-is. I will use AI to write code quickly, but will not be used to generate user-facing content for these mods.
Here are some of my writing goals when writing content for Vanilla Expanded:
	- Events should not show up super frequently. This has two knock-on effects:	
		1.) It makes each option feel more valuable, since it's the player (hopefully) isn't being inundated 
		2.) It doesn't throw a bunch of stuff at the player at once.
	- Event writing should make the NPCs in the character's life more interesting and relevant-feeling to they're goings-on.
		- To this end, we should strive t o minimize events that create characters out of thin air, and instead work with the characters that already exist in the background of the player's story.



### Vanilla Criminals & Conspiracies Expanded
	## Gallowsbait Expansion
		- When a ruler exiles you for being a criminal, it would be nice to be able to use an available hook on them to cancel the exiling.
		- An Infamy system, possibly piggybacking off of the Legitamacy system. 
			- Your Infamy value decreases on a monthly basis and is increased by completing criminal contracts. Over a certain threshold (modified by the personality of your liege, as well as whether he's your boss), you get exiled.
		- Black markets
		- Public execution event (either for you if you are Gallowsbait and imprisoned, or for any gallowsbait characters you capture. Maybe it's a modifier on an execution).
		- Traveling should decrease your infamy as well. Not that you should be able to just travel from England to France and back to no longer be a criminal.
## Conspiracies
	- Basically upgraded schemes.
	- AI plots and schemes don't really feel like they have an overarching goal. In addition, beyond recruiting agents or puppeting priests/rulers, there isn't really a way for the AI to cooperate for a larger goal.  
	- There should be "Conspiracies" of NPCs that are all working toward a common goal, such as:
		- Getting a certain character/dynasty on a certain throne, perhaps with subtypes like:
			- Restoring a family's lands to them
			- Replacing the ruler with a claimant
			- Putting a dynasty on a foreign throne via marriage and inheritance
			- Getting a certain candidate elected to a title
			- Making a certain character the heir to a title
		- Killing a certain disliked character.
		- Break a betrothal/marriage
		- Wiping out an entire rival house in a blood feud
		- Free a prisoner
		- Kidnap someone
		- Fracture a rival alliance
		- Drive someone out of court
		- Establish a regency and change laws
		- Convert a county's religion or culture
		- Make a regency permanent
	- Basically, there's a conspiracy leader, who has a certian common goal for the conspiracy to work toward, which is determined by a personality-influenced roll. The different conspiracy types require diverse interactions from its participants. This means a lot of calculations, so I think it makes sense that, if you are a member of a conspiracy, you cannot also be a conspiracy leader. In addition, it probably can't be incredibly dynamic without making the game slow down a ton.
	- As scheme leader you get a bunch of events that lead to your developing the conspiracy against the conspiracy target. I'm imagining CK2-style narrative events, but it could also just be a menu.
	- Characters get invited to the conspiracy if they have access to certain interactions or schemes that would be useful to the conspiracy. 
		- So, if there's a blood feud between houses and one/both of them set up a conspiracy, the person who establishes it should start inviting both family members and others who have a high murder scheme success chance on the bevy of targets. They then all coordinate their schemes. Upon these schemes becoming known, or possibly upon the first few deaths, a notification event fires for the conspiracy target, and they get the opportunity to open their own conspiracy in retaliation (possibly abandoning their current one). Obviously AI should take this a portion of the time.
	## Spymasters
		- Perhaps you need a spymaster or chancellor to be in charge of certain conspiracies. Like, there could be different types of conspiracies.
			- Maybe an example of a martial conspiracy is one to raise an army of co-conspirators to rise against your liege (although this is probably mostly covered with the faction system. Maybe it could be a "Promote Faction" conspiracy)
	## Murder
		- I wish that there were more variety in events related to murder schemes. Maybe we can keep the regular schemes, and have periodic events that spawn agents ("This guy is the carpenter who is going to saw through the supports of your rival's balcony" or some such type of agents). 
		- On that note, dynamic agents would be fascinating if we could implement them.
		- Events that fire during activities 
	## Partners in Crime
		- Enabled if you also have the Frienships mod installed/have the Friendship game rules enabled.
	## Seduction

	## Torture



### Vanilla Friends & Family Expanded
	- In general, I feel like each category should allow for some sort of interaction with each of the different government types.
	## Children
		# Small Children
			- Wards and Wardens came out, but it's been a little while since it came out, and there's a bit of a dearth of events related to being a child, in comparison to the other events, now.
			- Children & Funerals
			- Children & Traveling
			- Childhood Rebellion (your kid dislikes your behavior, and an event pops up where they might develop a trait opposite one of yours)
		# Adult Children
			- Your childhood should have a meaningful impact on your character when they become an adult.
			- Any parenting events we add should also have their corresponding event from the child's perspective.
	## Parents
		- A suite of activity-related events wherein your child asks if they can attend an activity.
		- You should be able to make decisions that affect your child into adulthood. Some events should raise character flags that allow events to fire later on in relation to their children.
			- For example, if you have made decisions in your child's life to 
		- Parent trait specific events. 
			- Things like alcoholic events, lazy events, etc.
		- Maybe a decision to seek a parent's advice regarding your own child.
		- Special events with your adult children, if they have positive or negative opinions of you.
		# Promises
			- You can make a promise to your child that you may or may not be able to keep.

	## Noble Houses
		- We need mechanics that cause noble houses to be both more inwardly dynamic, allowing for generational rivalries between father and son (for example), as well as outwardly united, working as a cohesive unit against other noble families.
		## House Blocs
			- I've been thinking about importing this from the Japanese feudal government type. It seems like it would allow for larger factionality in the game.
		## House Favor
			- This is a number that represents how favored any given character in the house is. It works like Candidate Score in Republics, or in the Holy Roman Empire. Family members can Acknowledge (cast their vote) a House Head out of a list of the top contenders. It can be increased by:
				- Swaying members of your House to have a positive Opinion of you.
 				- Increasing your title rank (from count to duke, or king to emperor).
  				- Performing acts of service to the House (sacrificing resources or making decisions in events that is a detriment to you, but buffs other members of your House).
		## House Unity
			- This is a number that represents the cohesion of the noble house, and how willing its members are to turn against each other. It is affected by:
				- House members having lower opinions of each other.
				- Can't come up with anything else.


	## Siblings
			- Sibling rivalries
			- Wholesome sibling interactions
				- For these events, I think I'd like it to be an extended event chain, like maybe on its own yearly pulse if it gets randomly fired
	## Extended Family
		- Perhaps there could be events that allow you to get claims on distant dynasty members' titles (or vice versa).
	## Friendships
		# Best Friendships
			- Try to add events and event chains to the same pool regarding random events.
		# Battle Brothers
			- Battle Brother events and friendship type.
		# Drinking Buddy
			- Drinking Buddy friendship
			- Pouring one out
		- Pen-pal relationships?
	## Pets
		- Greater variety of pet types
		- Pets participating in battle
		- 

### Vanilla Commoners & Courtiers Expanded
	## Vanilla Majesty Expanded
		- Events related to vassals acknowledging your crown.
	## Court  Positions
		- Throne room duels:
			- A character with a significantly negative opinion of you challenges you to a duel while you are holding court.
			- Two rival vassals come to you to arbitrate a duel to the death between them.
			- A character who has commit a crime (ergo, someone who is either a Prisoner or who you are able to imprison) comes to you and demands a trial by combat for their freedom.
	## Council-Related Positions
		- Hanging a random gallowsbait character (if any non-player ones exist in the local area, then invent one)
	## Women Expanded
		- There isn't a huge difference between playing as men and playing as women, most especially when it comes to the event descriptions. Women had a unique role in medieval Europe, and it would be nice for CK3 to reflect that.
		- Interactions with children
		- Interactions with vassals
		- Interactions
	## Gossip

	## Societies

	## Hostages

	## Knights

	## Peasants

	## House Rivalries


### Vanilla Feudalism Expanded
	## Regencies

	## Noble Houses

	## Factions

	## Succession

	## Diplomacy

	## Alliances

	## Treaties


### Vanilla War Expanded
	## Vanilla Marshals Expanded

	## Vanilla Strategists Expanded

	## Vanilla Overlords & Authority Expanded

	## Vanilla Knights & Gallantry Expanded
	
	## Vanilla Battles Expanded
		- Battle Events
		- Battle injuries

# Vanilla Learning Expanded
	### Vanilla Chaplains Expanded

	### Vanilla Doctors Expanded

	### Vanilla Scholarship Expanded
		- Maybe you can build an observatory and go eccentric looking at the stars?

	### Vanilla Theology Expanded

# Vanilla Prowess Expanded
	### Vanilla Knights Expanded

### Vanilla Empires Expanded
	## Holy Roman Empire
	## Roman Empire

# Vanilla Meritocracies Expanded

### Vanilla Republics Expanded
	## Roman Republic
		- (In a thread all about dissapointment around the mechanics of the Roman Republic) "There's already a system that would be perfect to simulate cursus honorum and make the task of filling up the senate automatic - the merit system of meritocratic realms."


# Vanilla Legends Expanded
	# Fix some Legends not displaying localization correctly if they're not about you (just need to add event triggers)


# Vanilla Eccentricity & Delusion Expanded
	# Witch Expansion
	# Supernatural Events & Chains

# Vanilla Diplomacy Expanded

# Vanilla Memories Expanded?

# Vanilla Crusades Expanded

### Vanilla Adventurers Expanded
	## Contracts

# Vanilla Camps Expanded

# Vanilla Barons Expanded


# Vanilla Artifacts Expanded
	### Vanilla Heirlooms Expanded
	### Vanilla Inspirations Expanded

# Vanilla Merchants and Trade Expanded
	- Perhaps rewrite the somewhat controversial event text
	- Move the gameplay away from "idling and waiting for events to pop up."

# Vanilla Patronage Expanded

# Vanilla Activities Expanded

# Vanilla Plagues Expanded

# Vanilla Infirmity Expanded
	----- Maybe you could combine this with Plagues Expanded to make Vanilla Diseases Expanded

# Vanilla Military Orders Expanded

# Vanilla Secret Societies Expanded

# Vanilla Intelligence Expanded

# Vanilla Genetics Expanded