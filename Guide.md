Works and function similarly to the original [Troop Designer](https://www.nexusmods.com/mountandblade2bannerlord/mods/2354). However there were some modifications to keep up to date with the current game version or to improve convenience.

# INSTALLATION
Download the mod, unpack it and put its content in 'Mount & Blade II Bannerlord\Modules'.
When launching the game, do not forget to check Troop Designer in the Mods tab.

# CUSTOM TROOP ROSTER SHORTCUT
Ctrl + P: to use while being on the campaign map, will open a troop management screen allowing you to pick units specified in an xml file.
Open 'TroopDesigner\ModuleData\custom_troop_roster.xml' in order to change the units available and put your own units.

# TROOP DESIGN TUTORIAL
First, access the Troop Designer screen from the main menu.

![image](https://user-images.githubusercontent.com/119555523/208298874-1da78cf5-0c50-40e5-ba82-21ea8dd39f5c.png)

You can start equipping the equipments that you want your custom troop to have.
![image](https://user-images.githubusercontent.com/119555523/208298913-43e5ce79-2a10-4eac-b95b-95414cf5390c.png)

Already have a troop in mind that you want to modify from? Click on "Load From Id".
* Character ID -> The id of the troop that you want to modify from
* Character Equipment Set ID -> The equipment roster you wish to load from. Regular troops usually have 1-3 different equipment rosters. Remember, we always start counting from 0! The first equipment roster is "0".
![image](https://user-images.githubusercontent.com/119555523/208298996-2dffae50-4cc4-40d5-b62b-3de896ef79d7.png)

Result from loading Sisterhood Follower:
![image](https://user-images.githubusercontent.com/119555523/208299118-5ad3d91d-3ae8-43cd-9313-42b962651ada.png)

Once you have finished designing a set of equipment roster, simply click "Add Equipment Set". This adds an equipment roster to the current unit. You can do this as many times as you like!
![image](https://user-images.githubusercontent.com/119555523/208299170-71f95f13-00b8-49c8-ab2f-7346c45661c0.png)

Once you have added the newly designed equipment rosters, please remember to add a civilian equipment roster (The equipment rosters for the character when they are in village/town)! Click on the "Civilian Outfit" button shown in the below picture:
![image](https://user-images.githubusercontent.com/119555523/208301748-e5784555-2600-411a-9bb7-507117e250bb.png)
Once you are done designing the civilian equipment roster, remember to press the "Add Equipment Set" button! You can add as many civilian equipment rosters as you like.

Once you are satisfied, click on "Output Character". If you have loaded a character id before, some of the information has been filled in for you, though please remember to change the ID!!! Otherwise the new custom character will override the original character...
![image](https://user-images.githubusercontent.com/119555523/208299343-90ddcf17-9577-4235-b0cf-b9d9fe3970be.png)
* Id -> The id of the character. Must be unique! If not, the custom troop will override the original troop that has that Id if you load it into the game.
* Name -> The name of the character. Does not need to be unique. However, why not give your characters a unique name that they deserve? :3
* Level -> The level of the character. Used to determine the tier of the troop.
    * Level 0: Tier 0
    * Level 6: Tier 1
    * Level 11: Tier 2
    * Level 16: Tier 3
    * Level 21: Tier 4
    * Level 26: Tier 5
    * Level 31: Tier 6
* Default Group -> The troop formation that they belong to. 
* Is Basic Troop -> Whether the character is at the start of a troop tree. (Recruits etc.)
* Is Female -> Whether the character is a female.
* Is Hero -> Whether the character is a hero. Untick if you are designing a troop. Tick if you are designing a wanderer/lord.
* Upgrade Requirement -> Whether a troop needs something to be upgraded to this current troop. Ticking will show a text box where you can input the requirement. Please only use ONE requirement!
    * ``ItemCategory.war_horse`` makes a war horse as a requirement for a troop to upgrade this current troop
    * ``ItemCategory.horse`` makes a normal horse as a requirement for a troop to upgrade this current troop
* Occupation -> What type of character it is supposed to be.
* Culture -> Culture of the character
    * ``vlandia``
    * ``empire``
    * ``sturgia``
    * ``aserai``
    * ``khuzait``
    * ``battania``
    * ``nord``
    * ``darshi``
    * ``vakken``
* Use Skill Template -> Whether to use a skill template
    * Skill Template: Go to ``{GameFolder}\Modules\SandBoxCore\ModuleData\sandboxcore_skill_sets.xml`` to check base game's skill sets ids
        * Remember to remove the quotation marks after copying...
    * Default Skill Value: <insert a random number>
        * Basically sets all skill levels to the number you provided.
* Face Template -> How the character will look like. Requires a template id
    * Go to ``{GameFolder}\Modules\SandBoxCore\ModuleData\sandboxcore_bodyproperties.xml`` to check all the "bodyproperty" ids. Use one as your face template id
        * Example: ``<BodyProperty id="fighter_vlandia">``
            * You will copy and paste ``fighter_vlandia`` into the Face Template text box.
* Upgrade Targets -> 2 troop options that the troop can be upgraded to. Leave blank if it shouldn't be upgraded
    * Please use the troop Id and not the names of the troops!
    * For example, if I want this troop of mine to upgrade to either Sword Sister or Vlandian Champion: 
![image](https://user-images.githubusercontent.com/119555523/208300786-3f906579-2c2b-4f08-af97-fdd185d65e48.png)

Once you are done, click "Output"!

You will find your created troop in:
```
{GameFolder}\Modules\TroopDesignerRewritten\ModuleData\output_characters.xml
```
![image](https://user-images.githubusercontent.com/119555523/208300953-ab1e31ba-df4b-42ee-8253-635bfb417bdd.png)


Congrats, you have a troop created! This guide will not go into adding the troops as a separate mod.

# QUICK TESTING FOR NEWLY CREATED TROOPS
For quick testing, copy and paste the ``output_characters.xml`` file into this folder:
```
{GameFolder}\Modules\TroopDesignerRewritten\ModuleData\troop_designer_characters
```

Rename the file to your own choice and open it. Add ``<NPCCharacters>`` at the top of the file and ``</NPCCharacters>`` at the end of the file.
* [Example] At the top:
![image](https://user-images.githubusercontent.com/119555523/208301107-c455f3cf-dd8d-47a3-86eb-952404732fbf.png)
* [Example] At the bottom:
![image](https://user-images.githubusercontent.com/119555523/208301131-18641593-283e-4a7e-82bd-4e17a5166b01.png)

Open the following file:
```
{GameFolder}\Modules\TroopDesignerRewritten\ModuleData\custom_troop_roster.xml
```
Change the id to the id of the troops you created! The original troops in the mod were made by the original [mod](https://www.nexusmods.com/mountandblade2bannerlord/mods/2354)'s author.
![image](https://user-images.githubusercontent.com/119555523/208301522-0634cef4-01a6-408a-b803-8b5d1836e1e3.png)


Afterwards, you can start a new game and while on the campaign map, press Ctrl + P to quickly open up the party menu. You can now add the troops to your party and test them in game!
![image](https://user-images.githubusercontent.com/119555523/208301409-ade5abe2-ae68-42be-af08-fa44d6f90e87.png)
