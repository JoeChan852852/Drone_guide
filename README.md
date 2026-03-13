# Basic working of a drone

```mermaid
flowchart LR
    subgraph Pilot_Input [User Control]
        RC[Remote Controller] -- 2.4GHz Signal --> RX[Receiver]
    end

    subgraph FC [Flight Controller]
        direction TB
        RX -- Stick Positions --> PID[PID Controller Algorithm]
        
        subgraph Sensors [IMU]
            Gyro[Gyroscope] -- Angular Velocity --> Filter[Filter]
            Accel[Accelerometer] -- Gravity/Tilt --> Filter
        end
        
        Filter -- "Actual Attitude" --> PID
    end

    subgraph Propulsion [Power & Movement]
        Battery[LiPo Battery] --> PDB[Power Distribution Board]
        PDB -- High Current --> ESCs[ESCs]
        PID -- Low Voltage Signal --> ESCs
        
        ESCs -- 3-Phase Power --> M1[Motor 1: CCW]
        ESCs -- 3-Phase Power --> M2[Motor 2: CW]
        ESCs -- 3-Phase Power --> M3[Motor 3: CCW]
        ESCs -- 3-Phase Power --> M4[Motor 4: CW]
    end

    %% Feedback Loop
    M1 & M2 & M3 & M4 -. Physical Movement .-> Gyro
    
    style FC fill:#f9f,stroke:#333,stroke-width:2px
    style Sensors fill:#bbf,stroke:#333
    style ESCs fill:#dfd,stroke:#333
