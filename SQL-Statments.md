# SQL Statments Info

On this page several SQL statements are displayed which can be inserted on phpmyadmin, for example to be able to insert several products or users when starting the website for the first time.

## **Products:** 

INSERT INTO `product`(`id`, `active`, `description`, `image_url`, `name`, `price`, `quantity`, `mana_type`)
VALUES (1,true,'Add 3 mana to your mana to your mana pool.','1','Dark Ritual','245.00','10','b');

INSERT INTO `file`(`id`, `path`) VALUES ('1','img/Produkte_img/cst-120-dark-ritual.jpg');

INSERT INTO `product`(`id`, `active`, `description`, `image_url`, `name`, `price`, `quantity`, `mana_type`) 
VALUES (2,true,'Flash, When Snapcaster Mage enters the battelfield, target instant or sorcery card in your graveyard gains flashback until end of trun. The flashback cost is equal to its mana cost.','2','Snapcaster Mage','11.00','50','u');

INSERT INTO `file`(`id`, `path`) VALUES ('2','img/Produkte_img/isd-78-snapcaster-mage.jpg');

INSERT INTO `product`(`id`, `active`, `description`, `image_url`, `name`, `price`, `quantity`, `mana_type`) 
VALUES (3,true,'Add 1 Mana to your mana pool.','3','Llanowar Elves','0.30','15','g');

INSERT INTO `file`(`id`, `path`) VALUES ('3','img/Produkte_img/m10-189-llanowar-elves.jpg');

INSERT INTO `product`(`id`, `active`, `description`, `image_url`, `name`, `price`, `quantity`, `mana_type`) 
VALUES (4,true,'Lightning Bolt deals 3 damage to target creature or player.','4','Lightning Bolt','2.00','25','r');

INSERT INTO `file`(`id`, `path`) VALUES ('4','img/Produkte_img/m10-146-lightning-bolt.jpg');

INSERT INTO `product`(`id`, `active`, `description`, `image_url`, `name`, `price`, `quantity`, `mana_type`) 
VALUES (5,true,'Remove target creature from the game. Its controller may search his or her library for a basic land card, put that card into play tapped, then shuffle his or her library.','5','Path to Exile','4.00','12','w');

INSERT INTO `file`(`id`, `path`) VALUES ('5','img/Produkte_img/con-15-path-to-exile.jpg');

INSERT INTO `product`(`id`, `active`, `description`, `image_url`, `name`, `price`, `quantity`, `mana_type`) 
VALUES (6,true,'Whenever Hans Eriksson attacks, reveal the top card of your library. If it`s a creature card, put it onto the battelfield tapped and attacking defending player or a planeswalker they control. Otherwise, put that card into your hand. When you put a creature card into your hand. When you put a creature card onto the battlefield this way, it fights Hans Eriksson.','6','Hans Eriksson','0.18','45','rg');

INSERT INTO `file`(`id`, `path`) VALUES ('6','img/Produkte_img/cmr-279-hans-eriksson.jpg');






## **Users:**

INSERT INTO `user`(`id`, `admin`, `password`, `username`, `email`, `active`) VALUES (1,true,'$2y$10$KmwQwJx87vyoLe9RVcKW2etbaZYwYN7nhKIvVvBVyXc1mOQqdCEie','admin','admin@magicfrog.at',true);

INSERT INTO `user`(`id`, `admin`, `password`, `username`, `email`, `active`) VALUES (2,false,'$2a$10$j7XbO5U9ycA7I3s46tQjz.2m7I268aRUDe3tiYSdRWdWuigoZNCfq','david1234','david@magicfrog.at',true);

INSERT INTO `user`(`id`, `admin`, `password`, `username`, `email`, `active`) VALUES (3,false,'$2a$10$UfgV4a30WaQom3kvwHrOXuePiMkFWL.bnyGvUzhim0fSm9FbvsW56
','emil1234','emil@magicfrog.at',true);

