# cbf_YOLOX

This repository contains information about YOLOX.

## YOLOX Architecture Diagram

```mermaid
graph TD
    Input[Input Image] --> Backbone
    
    subgraph Backbone [CSPDarknet Backbone]
        Stem
        Dark2
        Dark3
        Dark4
        Dark5
    end
    
    Stem --> Dark2 --> Dark3 --> Dark4 --> Dark5
    
    subgraph Neck [PAFPN Neck]
        P3_in
        P4_in
        P5_in
        P3_out
        P4_out
        P5_out
    end
    
    Dark3 --> P3_in
    Dark4 --> P4_in
    Dark5 --> P5_in
    
    P5_in --> P5_out
    P4_in --> P4_out
    P3_in --> P3_out
    
    subgraph Head [Decoupled Head]
        Cls_Branch[Classification Branch]
        Reg_Branch[Regression Branch]
    end
    
    P3_out --> Head
    P4_out --> Head
    P5_out --> Head
    
    Head --> Output[Object Detections]
```
