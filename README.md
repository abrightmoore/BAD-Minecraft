# BAD-Minecraft
Bedrock Add-On Dev for Minecraft is a configuration framework for making real working Minecraft Bedrock Add-Ons

# Examples
- https://github.com/abrightmoore/the-one-ring-add-on
- https://github.com/abrightmoore/Backtrack-Community-Edition-Add-On
- https://github.com/abrightmoore/timeline-add-on

# How it works
You define your Add-On in meta-data and pass around a CONTEXT that defines what functions get called and what they do. Many common tasks are templated so you don't necessarily need to write any code unless you're extending the framework.

BAD Minecraft provides a Map called PRODUCT that defines what should happen in your project. it includes:
- Responding to a player using a custom or vanilla item
- Regular repeating Player or per-Dimension tasks
- Scheduled activities
- Detecting items in equipment slots or inventory
- Applying effects
- Consistently handling notifications using messages, titles, particles, entities, sounds, etc.
- Yielding control when things take too long

The goal is to simplify your workflow and create well-behaving Add-Ons.

# How to use it

The framework requires two global variables that define what to call things in your Add-On:

    const NAMESPACE = "twf_gce:"
    const GUIDE_BOOK_NAME = "GARLIC Guide"

Then you need to make some decisions about what the Add-On does, and add some settings to the PRODUCT Map.

# Apply an effect when the player holds an item
When you want to take some action or apply an effect when the player holds an item in their hand, configure an entry on the each_player section like this one. In this example the player is given invisibility when holding an item:

	each_player : [
		{
			player_inventory_scan : {
				action: player_item_scan,
				ticks : 1,
				items : [ // Table of effects to apply when player has item/in equipment slot
					{
						ticks: 20,
						what: "twf_tor:the_one_ring",	// Item
						where: [ "Offhand", "Mainhand" ],
						action: entity_apply_effects,
						effects: [
							{
								what: "minecraft:invisibility",	// Get this from vanilla-data TypeScript defs.
								when: 25,
								options: {
									amplifier: 1,
									showParticles: false	// Node: Command line is hide particles
								}
							}
						]
						
					}					
				]
			}
		}

# Give the player items when they spawn into the world
Often it is a good practise to give the player items to help them in their journey with your add-on. This example shows the format used to specify what items should be created and any particle effects and messages the player should see:

	on_spawn_player : {
		action : give_items,
		items: [ 
			{
				what: "minecraft:book",
				amount: 1,
				name: GUIDE_BOOK_NAME
			}
		],
		tag_player: { key: NS+"spawn_items_given1", val: 1 },
		notify : {
			msg : "New Items!",
			description : "Check your inventory.",
			duration : 200,
			particles : [
				{	
					what: "minecraft:large_explosion"
				},
				{	
					what: "minecraft:large_explosion"
				}					
			],
			sounds : [
				{
					what: "random.explode",
					who: "player",
					volume: "1.0",
					pitch: "random"
				}
			]
		}
	},

# Do something when the player uses an item
In this example the action is a function in your script. Shown is the default framework action for showing a ui form with buttons to manage notification settings. You can simply configure the language file to describe your Add-On if your needs are simple:

	on_player_use_item : [
		{
			what : "minecraft:book",
			name : GUIDE_BOOK_NAME,
			action : guide_book_show
		}
	]

# Check for entities in each dimension and take action
Sometimes it is more efficient to work with each dimension instead of each player. In this example the action is a function that takes the current Map context and is passed the dimension that is being iterated on. Within the function you can query entities or perform other tasks.

	each_dimension: [
		{
			convert_proto_encounter : {
				action: convert_proto_encounter,
				ticks: 1
			}
		}
  
