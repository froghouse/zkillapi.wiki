To use the API simply include the zkill.php file in your project. Please note that all classes in this API are defined under the zKillAPI namespace. 

    <?php 
        require_once('zkill.php');
        $zkill = new \zKillAPI\zKill(<corpID>, <allianceID>);
    
        foreach($zkill->get() as $kill)
        {
            // Use the data here...
            // E.g. use the kill mail class to access the data in an easy way
            $killmail = new \zKillAPI\KillMail($kill);
    ?>

