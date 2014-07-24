zatim jenom nastrel, model udelame pozdeji az se dohodneme na tabulkach.
'@' znamena, ze to bude hodnota ciziho klice

databases:
* users (userid, login, password, last_logon, last_page, email)
* weapons (weaponid, display_name, description, weight, price, damage)
* skills (skillid, display_name, description, type, default_value)
* perks (perkid, display_name, description, price)
* quirks (quirkid, display_name, description, price)
* attributes (attributeid, display_name, description, price)
* attributestocharacter (@attributeid, @characterid)
* characters (characterid, @user_created, name)
* character_details (@characterid, remaining_health, picture_path)
* inventories (invetoryid, @characterid, @itemid, @weaponid)
* NPCs (npcid, name, description, _weapons?_, _inventory?_)
* towns (townid, name, description, location)
* CVs (cvid, @characterid, question, answer)
* animals (animalid, name, description, health, strength)