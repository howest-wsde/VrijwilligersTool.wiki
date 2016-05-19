# Dummy Test data for the database
```
USE homestead;
 
INSERT INTO `person` (`id`,`firstname`,`lastname`,`username`,`passphrase`,`street`,`number`,`postalcode`,`bus`,`city`,`email`,`telephone`,`linkedin_url`) VALUES (1,'Thibault','Durnez','ThibaultDurnez','$2y$15$aKi1WxtlgxEIJxpm2SuLkuhd2OqMhw.yZKhDPwoBwesDOchCmBoP.','Ter Gracht',64,8560,NULL,'Moorsele','thibault.durnez@student.howest.be','0476455909','thibault');
INSERT INTO `person` (`id`,`firstname`,`lastname`,`username`,`passphrase`,`street`,`number`,`postalcode`,`bus`,`city`,`email`,`telephone`,`linkedin_url`) VALUES (2,'Koen','Missault','KoenMissault','$2y$15$NOKlDvekuccyUGnkjcFrcOapxQ3SEEQ7lefjYWyMAqdif.L/r3iUC','Domien Craccostraat',54,8800,NULL,'Roeselare','Koen.missault@student.howest.be','012346879','/koen');
INSERT INTO `person` (`id`,`firstname`,`lastname`,`username`,`passphrase`,`street`,`number`,`postalcode`,`bus`,`city`,`email`,`telephone`,`linkedin_url`) VALUES (3,'Robin','Deblaere','RobinDeblaera','$2y$15$yjCz8/RN3RJpTptvyHNce.6PPgJ1cjK4R1V/wUpa8NK4k2TESCvyO','Oudstrijderslaan',13,8800,NULL,'Roeselare','robin.deblaere@student.howest.be','0364859473','/robin');
INSERT INTO `person` (`id`,`firstname`,`lastname`,`username`,`passphrase`,`street`,`number`,`postalcode`,`bus`,`city`,`email`,`telephone`,`linkedin_url`) VALUES (4,'Koen','Cornelis','KoenCornelis','$2y$15$wG5rQWswckWjFRq095PLC.BicYFegMW4UkntKTVkdUD8FB6yWTug6','Sint-Amanddstraat',135,8800,NULL,'Roeselare','koen.cornelis@howest.be','0468794563','/koenCornelis');
INSERT INTO `person` (`id`,`firstname`,`lastname`,`username`,`passphrase`,`street`,`number`,`postalcode`,`bus`,`city`,`email`,`telephone`,`linkedin_url`) VALUES (5,'Benedikt','Beun','beuntje','$2y$15$HXW84ZjMMLeEJUCgvaCvdeZU7LQpbIaWimDHnEKuE/yQyg7hehjCy','Haverhuisstraat',41,8870,NULL,'Izegem','benedikt.beun@howest.be','0476896531','/BenediktBeun');
INSERT INTO `person` (`id`,`firstname`,`lastname`,`username`,`passphrase`,`street`,`number`,`postalcode`,`bus`,`city`,`email`,`telephone`,`linkedin_url`) VALUES (6,'Jelle','Criel','jelleCriel','$2y$15$1lofISscV7m5n4ieUebbBuzXzUdjoDG/tGI9OesmwTyYxxVaXcRtO','Heirweg',15,8800,20,'Roeselare','jelle.criel@student.howest.be','0564879315','/jellecriel');
 
 
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (1,NULL,'creativiteit');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (2,1,'knutselen');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (3,1,'bloemschikken');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (4,1,'tekenen');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (5,1,'schilderen');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (6,1,'naaien');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (7,1,'breien');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (8,1,'fotografie');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (9,1,'fotoverwerking op computer');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (10,NULL,'handigheid');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (11,10,'herstellen');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (12,11,'fietsen herstellen');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (13,11,'elektronica herstellen');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (14,11,'andere');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (15,10,'klussen bij iemand');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (16,NULL,'Leefbaarheid');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (17,16,'tuinieren');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (18,16,'eigen groenten kweken');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (19,16,'milieubewustheid');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (20,16,'zwerfvuil / bladeren opruimen');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (21,16,'deelnemen aan milieuacties');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (22,NULL,'Dieren');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (23,22,'dieren verzorgen');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (24,NULL,'Sport en beweging');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (25,24,'wandelen');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (26,24,'sport graag');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (27,24,'groepssporten');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (28,24,'sportpartner zijn/zoeken');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (29,24,'Voetbal');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (30,24,'Tennis');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (31,24,'Vissen');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (32,24,'Volleybal');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (33,24,'Judo');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (34,24,'Schaken');
INSERT INTO `skill` (`id`,`parent_id`,`name`) VALUES (35,NULL,'Muziek');
 
 
INSERT INTO `organisation` (`id`,`creator_id`,`name`,`email`,`street`,`number`,`postal_code`,`bus`,`city`,`telephone`,`description`,`urlid`) VALUES (1,1,'Familiezorg West-Vlaanderen vzw','info@fwv.be','Leenstraat',31,8800,0,'Roeselare','051220801','Familiezorg West-Vlaanderen vzw is een autonome en integrale thuiszorgdienst, werkzaam in West-Vlaanderen en in de grensgebieden van Oost-Vlaanderen.\n\nMet ruim 65 jaar ervaring biedt Familiezorg West-Vlaanderen vzw een volledig thuiszorgaanbod van professionele en vrijwillige zorg.\nU kan bij ons terecht voor o.a. gezinszorg, eerste zorg bij thuiskomst uit het ziekenhuis, kraamzorg, praktijkhulp, oppashulp, info en advies, vorming, ergotherapie, ...\nOnze meer dan 2000 medewerkers gaan graag met u op weg. ','Familiezorg-West-Vlaanderen-vzw');
INSERT INTO `organisation` (`id`,`creator_id`,`name`,`email`,`street`,`number`,`postal_code`,`bus`,`city`,`telephone`,`description`,`urlid`) VALUES (2,2,'Buddywerking Vlaanderen','info@bdw.be','Wallenstraat',46,8800,0,'Roeselare','0475851333','Mensen met een psychische kwetsbaarheid raken soms sociaal geïsoleerd en vinden moeilijk aansluiting bij anderen in de samenleving. Buddywerking Vlaanderen wil voor deze mensen via een vriendschappelijk contact dit isolement gaan doorbreken. De vrijwilliger (=buddy) gaat om de twee weken langs bij een persoon met psychische problemen (=deelnemer). Er wordt een gewoon sociaal contact aangeboden waarin er eenvoudige vrijetijdsactiviteiten (een babbel, een wandeling of fietstocht, bioscoopbezoek , een culturele activiteit ,...) worden gedaan die beiden aangenaam vinden. Het duo wordt ondersteund door de projectverantwoordelijke. De buddy krijgt een degelijke vrijwilligersverzekering, de nodige vormingsmomenten , intervisie en coachingsgesprekken met de vrijwilligersverantwoordelijke .','Buddywerking-Vlaanderen');
INSERT INTO `organisation` (`id`,`creator_id`,`name`,`email`,`street`,`number`,`postal_code`,`bus`,`city`,`telephone`,`description`,`urlid`) VALUES (3,3,'Oxfam Wereldwinkel','info@oxfam.be','Noordstraat',156,8800,0,'Roeselare','051208856','Heb je zin om vrijwilliger te worden bij Oxfam-Wereldwinkels, net zoals 8.000 andere Vlamingen? Ontdek dan snel wat we jou te bieden hebben. Extra handen om te helpen in de wereldwinkels zijn altijd welkom. Of denk je graag mee over de manier waarop we eerlijke handel het best in praktijk omzetten? Dan ben je welkom in onze beleidsorganen.','Oxfam-Wereldwinkel');
 
 
INSERT INTO `person_has_skill` (`person_id`,`skill_id`) VALUES (1,2);
INSERT INTO `person_has_skill` (`person_id`,`skill_id`) VALUES (1,3);
INSERT INTO `person_has_skill` (`person_id`,`skill_id`) VALUES (2,5);
INSERT INTO `person_has_skill` (`person_id`,`skill_id`) VALUES (2,9);
INSERT INTO `person_has_skill` (`person_id`,`skill_id`) VALUES (2,14);
INSERT INTO `person_has_skill` (`person_id`,`skill_id`) VALUES (3,4);
INSERT INTO `person_has_skill` (`person_id`,`skill_id`) VALUES (3,20);
INSERT INTO `person_has_skill` (`person_id`,`skill_id`) VALUES (4,7);
INSERT INTO `person_has_skill` (`person_id`,`skill_id`) VALUES (5,14);
 
 
INSERT INTO `testimonial` (`id`,`sender_id`,`receiver_id`,`value`,`approved`) VALUES (1,1,2,'Hij heeft dat zeer goed gedaan we zijn content van hem!',1);
INSERT INTO `testimonial` (`id`,`sender_id`,`receiver_id`,`value`,`approved`) VALUES (2,2,3,'dat kan beter!',0);
INSERT INTO `testimonial` (`id`,`sender_id`,`receiver_id`,`value`,`approved`) VALUES (3,3,4,'We zijn blij dat hij weg is!',1);
INSERT INTO `testimonial` (`id`,`sender_id`,`receiver_id`,`value`,`approved`) VALUES (4,4,1,'zeer content over hem!',1);
 
 
INSERT INTO `vacancy` (`id`,`organisation_id`,`title`,`description`,`startdate`,`enddate`,`urlid`) VALUES (1,1,'vrijwilliger in de thuiszorg','Aanvullende Thuiszorg (ATZ) biedt thuisoppas en -assistentie bij hulpbehoevende ouderen, chronisch zieken, verwarde personen, terminaal zieken, … . Aanvullende Thuiszorg is een initiatief van Familiezorg West-Vlaanderen vzw.\nWij zijn steeds op zoek naar nieuwe gemotiveerde medewerkers!\nAanvullend op de mantelzorg en de professionele zorg, biedt de ATZ-vrijwilliger oppas en gezelschap. Daarnaast geeft hij/zij ook ondersteuning bij een aantal kleine zorgtaken zoals in en uit bed of zetel helpen, begeleiden naar het toilet, hulp bieden bij eten en drinken, een wandeling maken,… De zorg gebeurt overdag of \"s nachts, in de week en/of in het weekend.\nDe vrijwilliger is verzekerd en ontvangt naast een fiscaal vrijgestelde onkostenvergoeding ook een degelijke professionele begeleiding en vorming.','2016-04-02 00:00:00','2016-04-30 00:00:00','vrijwilliger-in-de-thuiszorg');
INSERT INTO `vacancy` (`id`,`organisation_id`,`title`,`description`,`startdate`,`enddate`,`urlid`) VALUES (2,2,'Buddy voor psychisch kwetsbare mensen','Mensen met psychische moelijkheden die zelfstandig wonen vinden vaak moeilijk aansluiting bij de maatschappij. Hoewel ze heel wat hulpverleners rond zich hebben missen ze gewone sociale contacten. Daarom is Buddycontact Roeselare- Tielt op zoek naar vrijwilligers afkomstig uit Midden West-Vlaanderen die bereid zijn om regelmatig een bezoek te brengen aan een persoon met psychische moeilijkheden.\n\nBedoeling is dat er samen activiteiten worden ondernomen zoals koffie drinken, een wandeling of uitstap maken, een sport- of culturele activiteit.\n\nVrijwilligers kunnen permanent rekenen op de ondersteuning van de vrijwilligersverantwoordelijke en krijgen een onkostenvergoeding.\n\nGeïnteresseerd? Neem dan vrijblijvend contact op met Cynthia De Busschere of Marian Deldaele op bovenstaande contactgegevens of op buddycontact.roeselare@debieweg.be','2016-05-12 00:00:00','2016-05-30 00:00:00','Buddy-voor-psychisch-kwetsbare-mensen');
INSERT INTO `vacancy` (`id`,`organisation_id`,`title`,`description`,`startdate`,`enddate`,`urlid`) VALUES (3,3,'Medewerker Wereldwinkel','We zijn op zoek naar toffe medewerkers om te helpen met verkopen en onderhouden van de wereldwinkel','2016-08-01 00:00:00','2016-08-31 00:00:00','Medewerker-Wereldwinkel');
 
 
INSERT INTO `vacancy_has_skill` (`vacancy_id`,`skill_id`) VALUES (1,2);
INSERT INTO `vacancy_has_skill` (`vacancy_id`,`skill_id`) VALUES (1,4);
INSERT INTO `vacancy_has_skill` (`vacancy_id`,`skill_id`) VALUES (1,19);
INSERT INTO `vacancy_has_skill` (`vacancy_id`,`skill_id`) VALUES (2,3);
INSERT INTO `vacancy_has_skill` (`vacancy_id`,`skill_id`) VALUES (2,23);
INSERT INTO `vacancy_has_skill` (`vacancy_id`,`skill_id`) VALUES (3,8);


INSERT INTO `organisations_administrators` (`person_id`, `organisation_id`) VALUES
(1, 1), (1, 2),  (2,1),  (2,2), (3,1), (3, 2), (4, 1), (4, 3), (5, 1), (5, 2),  (6, 1), (6, 3);
```