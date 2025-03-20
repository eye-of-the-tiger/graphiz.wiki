```mermaid
classDiagram
    class Животное {
        +String имя
        +издатьЗвук()
    }
    class Собака {
        +лаять()
    }
    Животное <|-- Собака