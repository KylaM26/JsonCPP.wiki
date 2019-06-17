Welcome to the JsonCPP wiki!

JSONCpp does not support (As of now):
1.) Reading data from a preexisting that is imported into the project
2.) Cannot support complex nesting of objects Example:
DONT SUPPORT:
Cannot nest accessories :(
`
	"player" : {
		"name" : "kyla",
		"level" : "1",
                "gear": {
                    "hat": "warrior's hat",
                    "robe": "robe of destruction",
                    "boots": "steel boots",
                    "accessories" : {
                         "necklace" : "some necklace",
                         "bracelet" :  "some bracelet"
                    }
                },

		"location" : {
		     "world" : "north pole",
		     "destination" : "santa's workshop",
		     "world-x-position" : "48543.2f",
		     "world-y-position" : "2849.9f"
		}

	}

`

DO SUPPORT:

`
	"player" : {
		"name" : "kyla",
		"level" : "1",
                "gear": {
                    "hat": "warrior's hat",
                    "robe": "robe of destruction",
                    "boots": "steel boots"
                },

                "accessories" : {
                      "necklace" : "some necklace",
                      "bracelet" :  "some bracelet"
                },

		"location" : {
		     "world" : "north pole",
		     "destination" : "santa's workshop",
		     "world-x-position" : "48543.2f",
		     "world-y-position" : "2849.9f"
		}
	}
`
How to use JSONCpp:

Step 1:
Include JSONCpp.h inside of your project.
`
#include "JSONCpp.h"
using namespace JSONCpp;
`

Step 2:
Create a JSONObject and give it a key (The nested json will be inside the main key).
`
JSONObject player("player");

`
Step 3:
Next, create a JSON
`
JSON nameJSON("name", "Kyla");
JSON levelJSON("level", "1"); // Store floats, doubles and integers as strings. Use StringToInt() to cast back into integer.

player.AddJSON(nameJSON); // You must add the JSON to the object 
player.AddJSON(levelJSON);
`
If you wish to add "ComplexJSON" inside of your player JSONObject:
`
ComplexJSON gearJSON("gear"); // Complex objects also need a key.

// Add the json you wish to nest to the gear object.
gearJSON.AddJSON(JSON("hat", "warrior's hat")); 
gearJSON.AddJSON(JSON("robe", "robe of destruction"));
gearJSON.AddJSON(JSON("boots", "steel boots"));

player.AddJSON(gearJSON); // Add the complex json to the JSONObject.
`

Step 4:
Once you are done adding "stuff" to your JSONObject, you must format the object
`
player.FormatObject();
`

Step 5:
Creating the JSONFile:
`
JSONFile jsonFile("playerJSON.json"); // Any file extension is fine.
`
Step 6:
Adding your JSONObject to your JSONFile object.
`
jsonFile.AddJSONObject(player);
`

Step 7:
Next, you must format the JSONFile
`
jsonFile.Format();
`

Step 8:
You can now access your object using keys
`
const std::string playerName = jsonFile.FindValueByKeys("player", "name"); 
const int playerLevel = StringToInteger(jsonFile.FindValueByKeys("player", "level"));
const std::string playerBoots = jsonFile.FindValueByKeys("player", "gear", "boots"); // Needs all three keys.

`