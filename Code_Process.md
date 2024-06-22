# Code Process for the Project

- Last Modified: 2024-06-22
- Author: Phill Weston

## Table of Contents

- [Code Process for the Project](#code-process-for-the-project)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Image Detection Flowchart](#image-detection-flowchart)
    - [Brief Flowchart](#brief-flowchart)
    - [Explanation of Each Step](#explanation-of-each-step)
    - [Full Flowchart](#full-flowchart)
    - [Breakdown of the Detailed Flow](#breakdown-of-the-detailed-flow)
  - [Model Training Flowchart](#model-training-flowchart)
    - [Brief Flowchart for Model Training](#brief-flowchart-for-model-training)
    - [Explanation of Each Step](#explanation-of-each-step-1)
    - [Full Flowchart for Model Training](#full-flowchart-for-model-training)
    - [Explanation of Each Step](#explanation-of-each-step-2)
  - [Model Validating Flowchart](#model-validating-flowchart)

## Introduction

This document provides a detailed overview of the code process for the project, including flowcharts for image detection, model training, and model validation. The flowcharts illustrate the sequence of steps involved in each process, from the initial setup to the final output. The code process is designed to be modular, scalable, and efficient, allowing for easy customization and extension.

## Image Detection Flowchart

### Brief Flowchart

```mermaid
graph TD;
    Start(Start Function) --> ParseInputs[Parse Input Types]
    ParseInputs --> SetupSource[Setup Source]
    SetupSource --> SetupDirectories[Setup Directories]
    SetupDirectories --> LoadModel[Load Model]
    LoadModel --> PrepareDataloader[Prepare Dataloader]
    PrepareDataloader --> RunInference[Run Inference]
    RunInference --> PerformNMS[Perform NMS]
    PerformNMS --> HandleOutputs[Handle Outputs]
    HandleOutputs --> End(End Function)

    style Start fill:#f9f,stroke:#333,stroke-width:4px
    style End fill:#ccf,stroke:#333,stroke-width:4px
```

### Explanation of Each Step

- **Start Function**: The beginning of the function execution.
- **Parse Input Types**: Adjusts input types for weights and classes, ensuring they are in the correct format for processing.
- **Setup Source**: Determines how to handle the source input, including checking if it's a webcam, a URL needing download, or a regular file.
- **Setup Directories**: Prepares directories for saving outputs like images and text files.
- **Load Model**: Loads the model onto the appropriate device and configures it for inference.
- **Prepare Dataloader**: Sets up the dataloader depending on the type of source (webcam or static image).
- **Run Inference**: Processes images through the model to detect objects.
- **Perform NMS**: Applies Non-Maximum Suppression to filter out overlapping bounding boxes based on confidence scores and IOU thresholds.
- **Handle Outputs**: Manages the saving of images, text files, and other outputs based on user settings.
- **End Function**: Marks the completion of the function execution.

### Full Flowchart

```mermaid
graph TD;
    Start(Start Function) --> ParseWeights[Check if weights is string]
    ParseWeights --> ParseClasses[Check if classes is string]
    
    ParseClasses --> SetupSource[Convert source to string]
    SetupSource --> CheckSourceType{Check Source Type}
    
    CheckSourceType --> IsWebcam[Webcam Source?]
    CheckSourceType --> IsURL[URL Source?]
    CheckSourceType --> IsFile[File Source?]
    
    IsWebcam --> SetupWebcam[Setup Webcam]
    IsURL --> CheckFile[Download and Check File]
    IsFile --> LoadFile[Load File as Normal]
    
    CheckFile --> SetupDirectories[Setup Directories]
    SetupWebcam --> SetupDirectories
    LoadFile --> SetupDirectories
    
    SetupDirectories --> CreateSaveDir[Create/Increment Save Directory]
    CreateSaveDir --> CreateLabelsDir[Create Labels Directory If Save Text]
    
    CreateLabelsDir --> LoadModel[Load Model]
    LoadModel --> SelectDevice[Select Computing Device]
    SelectDevice --> LoadModelDetails[Load Model with Weights and Data]
    
    LoadModelDetails --> PrepareDataloader[Prepare Dataloader]
    PrepareDataloader --> SetupDataloader[Setup Dataloader Based on Source]
    
    SetupDataloader --> RunInference[Run Inference]
    RunInference --> InitInference[Initialize Inference Setup]
    InitInference --> PerformInference[Perform Model Inference]
    
    PerformInference --> PerformNMS[Perform NMS]
    PerformNMS --> ProcessResults[Process Detection Results]
    
    ProcessResults --> SaveResults[Save Results]
    SaveResults --> DisplayResults[Display or Stream Results]
    
    DisplayResults --> CheckUpdates{Check for Updates}
    CheckUpdates --> UpdateModel[Update All Models If Set]
    CheckUpdates --> End(End Function)

    style Start fill:#f9f,stroke:#333,stroke-width:4px
    style End fill:#ccf,stroke:#333,stroke-width:4px

```

### Breakdown of the Detailed Flow

- **Start Function**: Entry point.
- **ParseWeights & ParseClasses**: Verifies if weights and classes need parsing.
- **Setup Source**: Converts the source to a string to handle different source types.
- **Check Source Type**: Determines whether the source is a webcam, URL, or file.
  - **Webcam Source?**: If the source is a webcam, set up webcam-specific configurations.
  - **URL Source?**: If the source is a URL, download the file and verify it.
  - **File Source?**: If it’s a file, proceed with loading it as usual.
- **Setup Directories**: Prepares directories for output, such as creating or incrementing directories for saving results.
- **Load Model**: Loads the detection model.
  - **Select Computing Device**: Chooses CPU or GPU based on availability and input.
  - **Load Model with Weights and Data**: Initializes the model with specified weights and configuration.
- **Prepare Dataloader**: Configures data loading based on the input source.
- **Run Inference**: Conducts detection using the loaded model.
  - **Initialize Inference Setup**: Prepares settings for inference.
  - **Perform Model Inference**: The model processes the input images.
- **Perform NMS**: Applies Non-Maximum Suppression to refine the detection outputs.
- **Process Results**: Handles detected objects and formats them as required.
- **Save Results**: Saves outputs in specified formats and directories.
- **Display or Stream Results**: Shows results in the interface or streams them.
- **Check for Updates**: Optionally checks and applies updates to the model.
- **End Function**: Marks the completion of the process.

## Model Training Flowchart

### Brief Flowchart for Model Training

```mermaid
graph TD;
    Start(Start of Main) --> CheckRank[Check Rank]
    CheckRank --> PrintArgs[Print Arguments]
    PrintArgs --> CheckGit[Check Git Status]
    CheckGit --> CheckReqs[Check Requirements]
    CheckReqs --> CheckResume[Check if Resuming]
    CheckResume --> CheckWandB[Check WandB Resume]
    CheckWandB --> GetCkpt[Get Checkpoint]
    GetCkpt --> LoadOpts[Load Options from Checkpoint]
    LoadOpts --> SetupDevice[Setup Device]
    SetupDevice --> CheckDDP[Check if DDP]
    CheckDDP --> InitDDP[Initialize DDP]
    InitDDP --> TrainEvolve[Train or Evolve?]
    TrainEvolve --> Train[Train Normally]
    Train --> CheckDestroyDDP[Destroy DDP?]
    CheckDestroyDDP --> DestroyDDP[Destroy Process Group]
    DestroyDDP --> End(End Function)
    TrainEvolve --> Evolve[Evolve Hyperparameters]
    Evolve --> End

    style Start fill:#f9f,stroke:#333,stroke-width:4px
    style End fill:#ccf,stroke:#333,stroke-width:4px
```

### Explanation of Each Step

1. **Start of Main**: The main function entry point.
2. **Check Rank**: Verify the rank of the process.
3. **Print Arguments**: Print the arguments passed to the function.
4. **Check Git Status**: Verify the status of the Git repository.
5. **Check Requirements**: Ensure all requirements are met.
6. **Check if Resuming**: Determine if the training is a resume from a previous state.
7. **Check WandB Resume**: Check if Weights & Biases (WandB) resume is enabled.
8. **Get Checkpoint**: Retrieve the checkpoint for resuming training.
9. **Load Options from Checkpoint**: Load the training options from the retrieved checkpoint.
10. **Setup Device**: Configure the device settings for training based on available hardware.
11. **Check if DDP**: Check if Distributed Data Parallel (DDP) mode is enabled.
12. **Initialize DDP**: Initialize the Distributed Data Parallel (DDP) process.
13. **Train or Evolve?**: Decide whether to proceed with normal training or hyperparameter evolution.
14. **Train Normally**: Perform the training process.
15. **Destroy DDP?**: Check if the Distributed Data Parallel (DDP) process group needs to be destroyed.
16. **Destroy Process Group**: Terminates the DDP process group if necessary.
17. **Evolve Hyperparameters**: Conduct hyperparameter evolution.
18. **End Function**: Marks the completion of the main function.

### Full Flowchart for Model Training

```mermaid
graph TD
    Start(Start of Main Function) --> Checks
    Checks{{"Check Rank (RANK in (-1, 0))"}} -->|True| PrintArgs[Print Arguments]
    PrintArgs --> CheckGit[Check Git Status]
    CheckGit --> CheckRequirements[Check Requirements]
    Checks -->|False| Resume[Proceed to Resume Check]
    
    CheckRequirements --> Resume[Proceed to Resume Check]
    Resume{{"Check if Resuming (opt.resume)"}} -->|True| CheckWandbResume{Check WandB Resume}
    CheckWandbResume -->|False| GetCkpt[Get Latest Run or Specified Checkpoint]
    GetCkpt --> CheckCkptFile{{"Check if Checkpoint File Exists"}}
    CheckCkptFile -->|Exists| LoadOpt[Load Options from Checkpoint]
    LoadOpt --> SetOptions[Set Config, Weights, and Resume Options]
    SetOptions --> LogResume[Log Resuming Information]

    CheckWandbResume -->|True| SetNewOpts[Set New Options from Inputs]
    Resume -->|False| SetNewOpts[Set New Options from Inputs]
    SetNewOpts --> OptChecks{{"Check if Config or Weights Specified"}}
    OptChecks -->|Specified| EvolveCheck{{"Check if Evolving (opt.evolve)"}}
    EvolveCheck -->|True| SetEvolveDefaults[Set Defaults for Evolving]
    SetEvolveDefaults --> DefaultNameCheck{{"Check Default Project Name"}}
    DefaultNameCheck -->|Default| SetDefaultName[Set Default Project Name]
    DefaultNameCheck -->|Custom| SetCustomName[Set Custom Name Based on Config]
    EvolveCheck -->|False| DeviceSetup[Setup Device]
    LogResume --> DeviceSetup[Setup Device]
    SetCustomName --> DeviceSetup
    SetDefaultName --> DeviceSetup

    DeviceSetup --> DDPSetup{{"Check if DDP Mode"}}
    DDPSetup -->|DDP| CheckDDPCompatibility[Check DDP Compatibility]
    CheckDDPCompatibility --> InitDDP[Initialize DDP]
    DDPSetup -->|Not DDP| TrainEvolveCheck{{"Check if Training or Evolving"}}
    InitDDP --> TrainEvolveCheck{{"Check if Training or Evolving"}}
    
    TrainEvolveCheck -->|Training| Train[Train Normally]
    Train --> DestroyDDPCheck{{"Check if Destroying DDP"}}
    DestroyDDPCheck -->|DDP and Rank 0| DestroyProcessGroup[Destroy Process Group]
    DestroyDDPCheck -->|Not DDP or Not Rank 0| End(End Function)
    
    TrainEvolveCheck -->|Evolving| Evolve[Evolve Hyperparameters]
    Evolve --> ReadHyp[Read Hyperparameters File]
    ReadHyp --> SetEvolveConditions[Set Conditions for Evolving]
    SetEvolveConditions --> EvolveLoop[Loop through Generations]
    EvolveLoop --> SelectParents[Select Parents for Next Generation]
    SelectParents --> Mutate[Apply Mutations]
    Mutate --> Constrain[Constrain and Round Values]
    Constrain --> TrainMutation[Train Current Mutation]
    TrainMutation --> LogMutation[Log Mutation Results]
    LogMutation --> PlotEvolution[Plot Evolution Results]
    PlotEvolution --> End
```

### Explanation of Each Step

1. **Start of Main Function**: The main function entry point.
2. **Checks**: Initial checks are performed based on the rank (process identifier in distributed training).
3. **Print Arguments**: The arguments passed to the function are printed.
4. **Check Git Status**: The status of the Git repository is verified.
5. **Check Requirements**: It is ensured that all requirements are met.
6. **Proceed to Resume Check**: The system determines if the training is a resume from a previous state.
7. **Check WandB Resume**: The system checks if Weights & Biases (WandB) resume is enabled.
8. **Get Latest Run or Specified Checkpoint**: The checkpoint for resuming training is retrieved.
9. **Check if Checkpoint File Exists**: The existence of the checkpoint file is verified.
10. **Load Options from Checkpoint**: The training options from the retrieved checkpoint are loaded.
11. **Set Config, Weights, and Resume Options**: The configuration, weights, and resume options are set.
12. **Log Resuming Information**: Information about resuming is logged.
13. **Set New Options from Inputs**: New options are set from inputs.
14. **Check if Config or Weights Specified**: It is checked if the configuration or weights are specified.
15. **Check if Evolving**: The system checks if hyperparameter evolution is enabled.
16. **Set Defaults for Evolving**: Default settings for evolution are set.
17. **Check Default Project Name**: The default project name is checked.
18. **Set Default Project Name**: The default project name is set.
19. **Set Custom Name Based on Config**: A custom name is set based on the configuration.
20. **Setup Device**: The device settings for training are configured based on available hardware.
21. **Check if DDP Mode**: The system checks if Distributed Data Parallel (DDP) mode is enabled.
22. **Check DDP Compatibility**: The compatibility of DDP is checked.
23. **Initialize DDP**: The Distributed Data Parallel (DDP) process is initialized.
24. **Check if Training or Evolving**: The system decides whether to proceed with normal training or hyperparameter evolution.
25. **Train Normally**: The training process is performed.
26. **Check if Destroying DDP**: The system checks if the DDP process group needs to be destroyed.
27. **Destroy Process Group**: The DDP process group is destroyed if necessary.
28. **Evolve Hyperparameters**: Hyperparameter evolution is conducted.
29. **Read Hyperparameters File**: The hyperparameters file is read.
30. **Set Conditions for Evolving**: The conditions for evolution are set.
31. **Loop through Generations**: The system loops through generations of mutations.
32. **Select Parents for Next Generation**: Parents for the next generation are selected.
33. **Apply Mutations**: Mutations are applied.
34. **Constrain and Round Values**: Values are constrained and rounded.
35. **Train Current Mutation**: The current mutation is trained.
36. **Log Mutation Results**: The results of the mutation are logged.
37. **Plot Evolution Results**: The results of the evolution are plotted.
38. **End Function**: Marks the completion of the main function.

## Model Validating Flowchart
