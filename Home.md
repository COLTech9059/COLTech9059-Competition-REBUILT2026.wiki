Welcome to the COLTech9059-Competition-REBUILT2026 wiki! This page will be a home for all of our program related documentation this season.

**Resources:**

[COLTech Website](https://www.coltech9059.org/)


[2026 Robot CAD](https://cad.onshape.com/documents/c767003784e7e03cb759c754/w/743ba475ed7f20bd20f1f305/e/5576ba2085dd2ff16cde2e38?renderMode=0&uiState=6983d2a94424749a90128384)

**Active Branches:**

_main_ - The primary functional branch, containing all of our comp-ready, (hopefully) fully functional code. It is protected by a ruleset, and pushes will only be approved once the code has been thoroughly tested.

_dev_ - The primary development branch, containing most of our in-progress code for subsystems, controls, etc. Most new code will be written on this branch, and merged into main later.

_dev_vision_ - The secondary development branch, used exclusively for vision and the associated code. All vision related tests, methods, commands, etc. will be developed and tested on this branch before being merged into dev or main. Primarily maintained and pushed to by [@Lunaradical](https://github.com/Lunaradical)

_template_sync_ - A standard RBSI branch for syncing with the template. We do not push to this branch.

_admin_ - Another standard RBSI branch, which we also don't push to.



**Subsystem Documentation:**

_Flywheel:_ A versatile flywheel class with both open & closed-loop control
       
    -Flywheel.java - Top level, highly abstracted class, designed for users to interact with.
    
    -FlywheelIO.java - Subsystem architecture in the form of an interface, designed only to act as a medium between the hardware classes and _Flywheel.java_

        -FlywheelIOInputs - Simple class nested within _FlywheelIO.java_ which contains the "inputs" for the subsystem

    -FlywheelIOSpark.java - Hardware class for interfacing with Spark motor controllers, SparkMAXes specifically. Contains the majority of logic and actual code of the subsystem.

    -FlywheelIOTalonFX.java - Hardware class for interfacing with TalonFX motor controllers. Contains the majority of logic and actual code of the subsystem.

    -FlywheelIOHybrid.java - Hardware class, like those above, but the flywheel is controlled by TalonFXs, and the feed motor is a SparkMAX

_Intake:_ A simple foldout intake class

    -Intake.java - Top level, highly abstracted class, designed for users to interact with

    -IntakeIO.java - Subsystem architecture in the form of an interface, designed only to act as a medium between the hardware classes and _Intake.java_

        -IntakeIOInputs - Simple class nested within _IntakeIO.java_ which contains the "inputs" for the subsystem

    -IntakeIOSpark.java - Hardware class for interfacing with Spark motor controllers, SparkMAXes specifically. Contains the majority of logic and actual code of the subsystem.

    -IntakeIOTalonFX.java - Hardware class for interfacing with TalonFX motor controllers. Contains the majority of logic and actual code of the subsystem.

    -IntakeIOHybrid.java - Hardware class, like those above, but the intake is controlled by a TalonFX, while the position motor is a SparkMAX

_Climber:_ A simple motor-driven climber class

    -Climber.java - Top level, highly abstracted class, designed for users to interact with

    -ClimberIO.java - Subsystem architecture in the form of an interface, designed only to act as a medium between the hardware classes and _Climber.java_

        -ClimberIOInputs - Simple class nested within _ClimberIO.java_ which contains the "inputs" for the subsystem

    -ClimberIOSpark.java - Hardware class for interfacing with Spark motor controllers, SparkMAXes specifically. Contains the majority of logic and actual code of the subsystem.

    -ClimberIOTalonFX.java - Hardware class for interfacing with TalonFX motor controllers. Contains the majority of logic and actual code of the subsystem.