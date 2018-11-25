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

        floorDAO.insert(floor1 = new Floor(1, "floor1"));
        floorDAO.insert(floor2 = new Floor(2, "floor2"));

        locationDAO.insert(location1 = new Location("1"));
        locationDAO.insert(location2 = new Location("2"));
        locationDAO.insert(location3 = new Location(-1, "none", null)); //!!!

        location_tagDAO.insert(location_tag1 = new Location_Tag("tag1", location1.getId()));
        location_tagDAO.insert(location_tag2 = new Location_Tag("tag2", location1.getId()));
        location_tagDAO.insert(location_tag3 = new Location_Tag("tag3", location2.getId()));

        nodeDAO.insert(node1 = new Node(1, 1, 1, location1.getId()));
        nodeDAO.insert(node2 = new Node(2, 2, 1, location1.getId()));
        nodeDAO.insert(node3 = new Node(3, 3, 2, location2.getId()));
        nodeDAO.insert(node4 = new Node(4, 4, 2, location2.getId()));

        edgeDAO.insert(edge1 = new Edge(node1.getId(), node2.getId(), 100));
        edgeDAO.insert(edge2 = new Edge(node3.getId(), node4.getId(), 100));
        edgeDAO.insert(edge3 = new Edge(node1.getId(), node4.getId(), 100)); '''


     