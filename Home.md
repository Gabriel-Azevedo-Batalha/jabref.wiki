# Tabela decisões/condições

| Decisão | Condição | Situação para True | Situação para False |
|:--:|:--:|:--:|:--:|
|43|this == o| this == o | this != o |
|46|o == null| o == null | o != null |
|46|getClass() != o.getClass()| **this** e **o** são de classes diferentes | **this** e **o** são de classes iguais|
|52|isEnabled() != that.isEnabled()| **o**(**that**) possui estado _enabled_ diferente de **this**| **o**(**that**) possui estado _enabled_ igual a **this**
|55|getName() != null | nome de **this** não é nulo | nome de **this** é nulo |]
|55|getName().equals(that.getName()) | o nome de **that**  é igual ao de **this**| o nome de **that**  é diferente do de **this** |
|55|that.getName() == null | o nome de **that** é nulo| o nome de **that** não é nulo |

# Casos de teste

| Número | Entradas | Saída esperada |
|:--:|:--:|:--:|
|1| this = new StudyDatabaseItem("Test", true)<br> o = item | True |
|2| this = new StudyDatabaseItem("Test", true)<br> o = null | False |
|3| this = new StudyDatabaseItem("Test", true)<br> o = new Object() | False |
|4| this = new StudyDatabaseItem("Test", true)<br> o = new StudyDatabaseItem("Test", false) | False |
|5| this = new StudyDatabaseItem("Test", true)<br> o = new StudyDatabaseItem("Testy", true) | False |
|6| this = new StudyDatabaseItem("Test", true)<br> o = new StudyDatabaseItem(null, true) | False |
|7| this = new StudyDatabaseItem(null, true)<br> o = StudyDatabaseItem("Test", true)<br> o = item | False |


