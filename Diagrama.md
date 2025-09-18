# Diagrama de Relaciones

```mermaid
erDiagram
    CLIENTE ||--o{ ITEMRENTADO : tiene
    ITEMRENTADO }o--|| ITEM : corresponde
    ITEM ||--|| TIPOITEM : pertenece

    CLIENTE {
        string documento
        string nombre
        string telefono
        string direccion
        string email
        boolean vetado
    }

    ITEMRENTADO {
        int id
        date fechainiciorenta
        date fechafinrenta
    }

    ITEM {
        int id
        string nombre
        string descripcion
        date fechalanzamiento
        double tarifaxdia
        string formatorenta
        string genero
    }

    TIPOITEM {
        int id
        string descripcion
    }
[Anterior: Operaciones](Operaciones) | [Volver al índice](Home) | [Siguiente: Conclusiones](Conclusiones)