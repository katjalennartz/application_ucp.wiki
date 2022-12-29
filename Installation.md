# First Steps
1. Als aller erstes alle Dateien aus dem **Upload Ordner**  hochladen. 
*(Achtung, ich stelle gerade nur die Sprachdateien für deutsch_du zur Verfügung.)*
2. Die memberlist.php anpassen. Entweder importiert ihr einfach den Patch, den ich zur Verfügung stelle (wenn ihr das Patches Plugin installiert habt), oder folgt der Anleitung in der Readme.md / bzw. hier im Wiki.
3. Einstellungen im ACP vornehmen (Konfiguration -> Einstellungen: admin/index.php?module=config) 
4. Steckbrieffelder erstellen (Konfiguration -> Steckbrief Einstellungen: admin/index.php?module=config-application_ucp )
5. Jetzt sollten man im User CP die Steckbriefe ausfüllen können.
		
Je nach Einstellungen, die ihr getroffen habt, müsst ihr die Felder selbst einbauen, oder sie werden ausgegeben. Die Variablen dafür findet ihr in der Übersicht (Steckbrief Einstellungen)

# Memberlist.php Anpassen

# **Mitgliederliste bearbeiten für Durchsuchbarkeit.**        
ich empfehle einfach die patches zu importieren             
ansonsten		          
suche:            
```
$query = $db->simple_select("users u", "COUNT(*) AS users", "{$search_query}"); 
``` 

ersetzen mit:           
```
$query = $db->query("SELECT count(*) as users 
	FROM ".TABLE_PREFIX."users u 
	LEFT JOIN ".TABLE_PREFIX."userfields f ON (f.ufid=u.uid)
	{$selectstring}
	WHERE {$search_query} ");
```

suche nach:  
```
$query = $db->query("SELECT u.*, f.* FROM ".TABLE_PREFIX."users u
LEFT JOIN ".TABLE_PREFIX."userfields f ON (f.ufid=u.uid)
WHERE {$search_query}
ORDER BY {$sort_field} {$sort_order}
LIMIT {$start}, {$per_page}"); 
```

ersetzen mit:  
``` 
$query = $db->query("SELECT u.*, f.* {$selectfield} FROM ".TABLE_PREFIX."users u
	LEFT JOIN ".TABLE_PREFIX."userfields f ON (f.ufid=u.uid)
	{$selectstring}
	WHERE {$search_query}
	ORDER BY {$sort_field} {$sort_order}
	LIMIT {$start}, {$per_page}"); 
```

