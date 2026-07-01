```mermaid
graph LR
    %% Simbol Unicode Orang Lidi khas untuk GitHub
    Customer["👤<br>Customer"]

    subgraph Book System
        UC1([Search Book])
        UC2([Validate Search Criteria])
        UC3([Display Error Message])
    end

    Customer --- UC1
    UC1 -.->|include| UC2
    UC2 -.->|extend| UC3
