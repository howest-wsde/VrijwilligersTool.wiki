# Database

## Commands

### Create database
`php bin/console doctrine:database:create`

### Update Schema
`php bin/console doctrine:schema:update --force`

### Validate schema
`php bin/console doctrine:schema:validate`

### Validation errors oplossen
* `php app/console doctrine:database:drop --force`
* `php app/console doctrine:database:create`
* `php app/console doctrine:schema:update --force`

## Schema

![alt tag](http://i.imgur.com/byfF6y7.png)

# Querry(sql)
```
use homestead;
SELECT Firstname, Lastname, Proficiency, skill.Name FROM volunteer
join volunteer_has_skillproficiency as vhs on vhs.volunteer_Id = volunteer.Id
join skillproficiency on skillproficiency.Id = vhs.skillproficiency_Id
join skill on skill.Id = skillproficiency.Type
```

# Querry(php/doctrine)
```
//all users
$em = $this->getDoctrine()->getManager();
$users = $em->getRepository('AppBundle:Volunteer')->findAll();

echo "Volunteers:";
echo "<br />";
foreach($users as $user)
{
    echo $user;
}
echo "<br />";
```