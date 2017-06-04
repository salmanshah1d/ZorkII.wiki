Welcome to the Road To Zion Wiki!

Notes for Mr. DesLauriers as a teacher:

- Room.dat file works like this:
  Room Name: name
  Room Description: description
  Exit Rooms: list of rooms you can go to in <Direction>-<Room Name>
  Room Items: list of items in the room in <Item>-<Weight>
  Room Enemies: list of enemies in the room in <Enemy Type>-<Name>
  Room NPC: list of NPC's in the room in <Name/Type>
  Conditions: conditions that need to be met to enter the room in <requirement>-<message if not>

- There are technically some magic numbers. In constructors like this:
  new Weapon("Sour Key-Blade", 5.0, 400, 40, 4); 5.0, 400, 40, and 4 are magic numbers, but it is explained what   
  metric each serves, so we have commented //string name, double weight, int cost, int power, int CritChance for 
  example
