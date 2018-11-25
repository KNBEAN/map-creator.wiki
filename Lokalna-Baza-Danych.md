### Zależności pomiędzy tabelami oraz główny opis zawartości tabel: 
Schemat bazy : https://github.com/KNBEAN/inteligentna-mapa-szpitala/wiki/Lokalna-baza-danych

Najważniejsze uwagi przy pracy z bazą:
* Usunięcie piętra powoduje usunięcie wszystkich obiektów wykorzystujących numer piętra jako `foreign key`, czyli z tabeli **nodes** zostaną usunięte wszystkie obiekty, których pole `floor` jest równe usuwanemu piętru.
* Usunięcie **node** powoduje usunięcie wszystkich połączonych do obiektu **edges** .
* Usunięcie **location** powoduje usunięcie wszystkich przypisanych do niej **location_tag**

### Zmiany w tabelach:
Tabela floors - oprócz reprezentacji warstw/pięter budynku zawiera w sobie pole określające ścieżkę do obrazu, który reprezentuje dane piętro w aplikacji.

### Przykładowa implementacja:
WAŻNE! **Nodes** nie należące do żadnej lokacji będą przypisywane lokacji -1. Aby ten proces działał należy w bazie umieścić **location** z `ID = -1`.
Poniższa implementacja umieszcza przykładowy zestaw danych.

```  
     DatabaseManager.createNewDatabase();
     DatabaseManager.createTables();

        floorDAO = new FloorDAOImp();
        location_tagDAO = new Location_TagDAOImp();
        locationDAO = new LocationDAOImp();
        nodeDAO = new NodeDAOImp();
        edgeDAO = new EdgeDAOImp();

        floorDAO.insert(new Floor(1, "floor1"));
        floorDAO.insert(new Floor(2, "floor2"));

        locationDAO.insert(new Location("1"));
        locationDAO.insert(new Location("2"));
        locationDAO.insert(new Location(-1, "none", null)); //For nodes without location_id

        location_tagDAO.insert(new Location_Tag("tag1", location1.getId()));
        location_tagDAO.insert(new Location_Tag("tag2", location1.getId()));
        location_tagDAO.insert(new Location_Tag("tag3", location2.getId()));

        nodeDAO.insert(new Node(1, 1, 1, location1.getId()));
        nodeDAO.insert(new Node(2, 2, 1, location1.getId()));
        nodeDAO.insert(new Node(3, 3, 2, location2.getId()));
        nodeDAO.insert(new Node(4, 4, 2, location2.getId()));

        edgeDAO.insert(new Edge(node1.getId(), node2.getId(), 100));
        edgeDAO.insert(new Edge(node3.getId(), node4.getId(), 100));
        edgeDAO.insert(new Edge(node1.getId(), node4.getId(), 100)); '''


     