```mermaid
  gantt
    dateFormat  YYYY-MM-DD
    axisFormat  %M:%D
    title Arduino GIGA R1 WiFi evaluations
    %% https://mermaid.js.org/syntax/gantt.html

        section Arduino library examples
        Hello GIGA                :done,    des1, 2023-03-01,2023-03-10
        Hello Blinks              :active,  des2, 2023-03-10, 3d
        Hello Scheduler           :         des3, after des2, 5d
        Hello Ethernet            :         des4, after des3, 5d

        section Custom examples
        Basic speed test          :crit, active, des5, 2023-03-11, 5d
        Multi-core test           :crit, active, after des5, 2d
        Create tests for parser             :crit, active, 3d
        Future task in critical line        :crit, 5d
        Create tests for renderer           :2d
        Add to mermaid                      :1d

        section Documentation
        Describe gantt syntax               :active, a1, after des1, 3d
        Add gantt diagram to demo page      :after a1  , 20h
        Add another diagram to demo page    :doc1, after a1  , 48h

        section Publishing
        Describe gantt syntax               :after doc1, 3d
        Add gantt diagram to demo page      : 20h
        Add another diagram to demo page    : 48h
```