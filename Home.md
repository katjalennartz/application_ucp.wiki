Hier findet ihr einige Erklärungen und auch die Beschreibung für komplexere Änderungen/Anpassungen :) 


# Beschreibung
Das Plugin ermöglicht es, unabhängig von Profilfeldern, Felder für den Steckbrief anzulegen. Diese werden in einem gesonderten Bereich im UCP angezeigt und können hier bearbeitet werden. Das Mitglied kann den Steckbrief bearbeiten und speichern und schließlich als fertig markieren und einreichen. Es wird automatisch ein Thread in der Steckbriefarea erstellt.       

**version: 1.1.3** (last update 6.5.2024)    	
	
**-> Update Script durchführen aus dem root verzeichnis, es gibt neue Felder in der Datenbank und eine neue Einstellung!** 

**geplante Features:** 
- Automatische Listen - evt. als Add On Plugin
- Aufspaltung im UCP
- Bewerberchecklist

**RPG Steckbriefsystem für MyBB.**
* Erstellen von Steckbrieffeldern im ACP
* Ausfüllen der Felder im UCP (speichern oder einreichen)
* Angeben einer Triggerwarnung (im ACP einstellen)
* Export von Steckbriefen im Profil
* Anzeige der Felder im Profil und Postbit (entweder gesammelt, oder einzeln)
* Verwaltung der ausgefüllten Steckbriefe im ACP
* WoB im Thread erteilen und in Gruppe einteilen
* WoB über Übersichtsseite verteilen
* Optional: bei WoB automatische Antwort im Thread
* Optional: durchsuchen/filtern der Mitgliederliste nach den ausgefüllten Feldern
* Optional: Zwischen Wob vergeben (Zweigeteilter Bewerbungsprozess) 
* Optional: Nachricht im Discord, wenn WoB gegeben wurde

## **Einstellungen ACP**
* Bewerbergruppe
* Steckbrief Frist
* Korrektur Frist
* Fristverlängerung (Tage)
* Fristverlängerung (Häufigkeit)
* Exportfunktion
* Area für die Steckbriefe
* Steckbriefthread (Vorlage)
* Charakter ein Gesuch? 
* Charakter betrifft andere?
* Art der Benachrichtigung
* Moderatoren Gruppen
* Anzeige im Profil
* Anzeige im Postbit
* Anzeige in der Memberlist
* Antworttext WoB 
* Antworttext WoB Inhalt
* Sollen Felder durchsuchbar sein (Mitgliederliste)
* Soll eine Triggerwarnung fürs Profil möglich sein?
* Paginierung ACP für Userlist
* Paginierung ACP für Feldliste
* Aufspaltung/Kategorien
* Aufspaltung - Tabs
* Defaultname Kategorie
* Zwischen WoB
* Logo für PDFs
* Discord Webhook


## **Templates**

* application_showthread_modbutton
* application_ucp_field_dynamic_popup
* application_ucp_filtermemberlist
* application_ucp_filtermemberlist_bit
* application_ucp_filtermemberlist_selectbit
* application_ucp_index
* application_ucp_index_bit
* application_ucp_index_modbit
* application_ucp_infos
* application_ucp_mods
* application_ucp_mods_bit
* application_ucp_mods_bit_wobform
* application_ucp_mods_prewob
* application_ucp_profile_trigger
* application_ucp_ucp_main 
* application_ucp_wobbutton


## **Stylesheet**
* application_ucp.css

## **Datenbank**
neue Tabellen: 
* mybb_application_ucp_fields (die angelegten Felder)
* mybb_application_ucp_management (verwaltung für Steckbriefannahme)
* mybb_application_ucp_userfields (die ausgefüllten Daten der User)

## **eingefügte Variablen**
* index: {$application_ucp_index} (anzeige alert)
* member_profile: {$aucp_fields} (anzeige Felder profil)
* member_profile: {$exportbtn} (anzeige Export button)
* member_profile: {$application_ucp_profile_trigger} (anzeige trigger warnung)
* showthread: {$give_wob} (wob form)
* postbit: {$post['aucp_fields']} (anzeige Felder)
* postbit_classic: {$post['aucp_fields']} (anzeige Felder)
* memberlist: {$applicationfilter} (anzeige suchfelder) , {$filterjs} (Javascript für Suchvorschläge)

## **Links**
* ACP Übersicht der Felder: boardadresse/admin/index.php?module=config-application_ucp
* Feld erstellen: boardadresse/admin/index.php?module=config-application_ucp&action=application_ucp_add
* Steckbriefe verwalten: boardadresse/admin/index.php?module=config-application_ucp&action=application_ucp_manageusers
* UCP: boardadresse/usercp.php?action=application_ucp
* Mod Übersicht: boardadresse/misc.php?action=aplication_mods

 			

