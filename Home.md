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
