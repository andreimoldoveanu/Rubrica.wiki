Benvenuto nella Quickstart Guide del Progetto della rubrica!

Dopo aver clonato il progetto, per eseguire il file bisogna avere fondamentalmente questi tre strumenti:
-	Java 8
-	Maven 3.3.9(personalmente uso questa versione)
-	MySql 

Per settare le credenziali di accesso al DataBase bisogna modificare il file > "projectPath"/src/main/resources/hibernate.cfg.xml

Le tabelle che ho creato(ve le ho esportate dal mio progetto) sono queste


```
SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;


CREATE TABLE `person` (
  `NAME` varchar(50) NOT NULL,
  `SURNAME` varchar(50) NOT NULL,
  `PHONE` varchar(10) NOT NULL,
  `ADDRESS` varchar(65) NOT NULL,
  `AGE` int(11) NOT NULL,
  `USER_ID` bigint(20) NOT NULL,
  `ID` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

CREATE TABLE `users` (
  `id` int(11) NOT NULL,
  `username` varchar(20) NOT NULL,
  `password` varchar(20) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;


ALTER TABLE `person`
  ADD PRIMARY KEY (`ID`),
  ADD UNIQUE KEY `ID` (`ID`),
  ADD UNIQUE KEY `ID_2` (`ID`);

ALTER TABLE `users`
  ADD PRIMARY KEY (`id`);


ALTER TABLE `person`
  MODIFY `ID` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=8;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
```

Una volta settate le tabelle eseguire da terminale nel path principale del progetto:

```sh
mvn clean install
```

Ora andate nella directory 
> "projectPath"/target

Vedrete che è stato creato un file dal nome `ContactsProject-jar-with-dependencies.jar`

una volta aperto il terminale vi basterà eseguire il comando

```sh
java -jar ContactsProject-jar-with-dependencies.jar
```

e la finestra si aprirà.

Ora non vi basta che entrare con le credenziali che avete messo nella tabella 'users' ed iniziare ad usare la rubrica.