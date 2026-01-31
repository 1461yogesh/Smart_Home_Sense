# Smart-Home-Sense-Portfolio
Transform your living space with Smart Home Sense, an intelligent IoT ecosystem driven by NodeMCU. Beyond simple remote control, it features "Smart Logic" that autonomously adapts appliances to real-time temperature data. Experience the future of responsive, energy-efficient home automation through a sleek web dashboard.

graph TD
    A[Start System] --> B[Initialize NodeMCU & Sensors]
    B --> C{Read DHT11 Sensor Data}
    C -->|Temp & Humidity| D{Check System Mode}
    
    D -- Auto Mode --> E{Is Temp > Threshold?}
    D -- Manual Mode --> F[Wait for Web/Switch Input]
    
    E -- Yes --> G[Trigger Relay ON]
    E -- No --> H[Trigger Relay OFF]
    
    F -->|User Clicks ON| G
    F -->|User Clicks OFF| H
    
    G --> I[Update Web Dashboard Status]
    H --> I
    I --> C
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style G fill:#bbf,stroke:#333,stroke-width:2px
    style H fill:#fbb,stroke:#333,stroke-width:2px
    
