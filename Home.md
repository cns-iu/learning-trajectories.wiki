## Learning Trajectories visualization wiki!

## Status: Active

## Goals (ordered by priority)

1.   **Implement learner trajectory dashboard** - production level visualization and layouts; includes main visualization (a), and supplementary visualizations of student performance/proficiency data (b)
     *    Learner Trajectory Network basemap 
          *   Linear network layout (highest priority) - visualize individual students interactions and transitions between
course modules; ![](http://ivmooc2018.cns.iu.edu/images/1.png)
          *   Temporal-coordinate layout (stretch) - visualize student with additional temporal dimension; comparison of multiple students.
          *   Force atlas layout
     *   Supplementary student/cohort visualizations 
          *   [Learner Performance and Participation Heatmap](http://demo.cns.iu.edu/webvis/learning-analytics/heatmap.html)
          *   Statistical visualizations of student activity and time (individual to group comparison) (e.g. box-plots)
          *   Track proficiency trajectory across assessment instruments (e.g. line graphs)
          *   Visualization of cohort activities (e.g. scatter plots)
2.   **Create an dynamic learner trajectory network** - A network visualization of individual student's interactions with and transitions between course modules, which allows a user to explore data and animate a student's activity in LMS over time.


3.   **Evolving Architecture** - visualization architecture should evolve to add new production visualizations as research questions and/or data sets emerge; 
     *   Works with existing e-learning technology standards - LTI and Caliper standards (see documentation links)
     *   Supplementary data sets on module learning objective and cognitive load.
4.   **Provide tools for data extractions** - data filters parameters should create subsets of data for a student that may be extracted for re-use in analysis or learning model.

## Links

Essential links for this project.
* GitHub Repositories
    *   [edx-studentcourseanalytics GitHub Repository (SOW 1)](https://github.com/mginda/edx-studentcourseanalytics)
        *   [Documentation of the edX Student Course Analytics Pipeline (Working Document) (BOX)](https://iu.box.com/s/tii1hbin1043oako5iuemm1p7skrh01v)
    *   [GitHub Repository](https://github.com/cns-iu/boeing2)
    *   [Project Board (on GitHub)](https://github.com/cns-iu/boeing2/projects)
    *   [Project Board (on ZenHub)](https://app.zenhub.com/workspace/o/cns-iu/boeing2)

*   CNS Server Directories and Structure
    *   Data for SOW 1 project: \\\smb.cns.iu.edu\projects\research\17-Boeing\
    *   Data for SOW 2 project: \\\smb.cns.iu.edu\projects\research\18-Boeing\
    *   Both projects use the same project organizational structure for accessing data
        *   Project Administration: .\admin\
        *   Data processing scripts: .\scripts\
        *   Raw unprocessed edX course data: .\data\edx\[course_ID]\[date]\
            *   edX Course State Data (course database): .\state\
            *   edX Event Logs: .\events\
        *   Processed data: .\data\sow1-PNAS-processingAnalysis\
            *   Processed course structure: .\course\
            *   Lists of student cohorts (edX IDs: .\userlists\
            *   Extracted student event logs: .\studentevents\
            *   Processed student event logs: .\studentevents_processed\
            *   Analysis results (aggregated data sets & visualizations): .\analysis\

*   Outputs
    *   [Demo Site](https://cns-iu.github.io/$PROJECT/)
    *   [Staging Site](https://cns-iu.github.io/$PROJECT/)
    *   [Production Site](http://cns.iu.edu/projects/$PROJECT)
    *   [Web Site](https://cishell.org)

### BOX Directories    
*   [18-Boeing2-AdditiveManufacturing](https://iu.box.com/s/powsngixmseezafoc1rf1r1apwtrtoqj)
    *   [IRB Directory](https://iu.box.com/s/pu8pmbikolqzwkbzr9zu75034cia4jhd)
*   CNS Restricted BOX Directories
    *   [17-Boeing-RESTRICTED-ACCESS (SOW 1)](https://iu.box.com/s/qawi3ivy52p7gutk6mkmgxp0wmqfzxbl)
    *   [18-CTSI-Boeing2-IU-RESTRICTED (SOW 2)](https://iu.box.com/s/172h75l1zxwxo7fbhbz2zenq9hqumxda)
        *   [CNS Boeing SOW 2 - Specification](https://iu.box.com/s/pxm5y7t3qwhdlvm9sanpzq7dkmmdm7o5)
        *   [RA Document](https://iu.box.com/s/aiqxx6wmpwboedqzsykzlvhdq4pbtrld)

## LMS Documentation, Data Standards, and Related Work
#### edX Research Documentation and GitHub Repositories
*   [edX Research Documentation](http://edx.readthedocs.io/projects/devdata/en/stable/index.html)
*   [edX Research Documentation: Events in the Tracking Logs](http://edx.readthedocs.io/projects/devdata/en/stable/internal_data_formats/tracking_logs.html)
*   [MITx Data Request Checklist](http://web.mit.edu/ir/mitx/)
*   [edX Organization GitHub](https://github.com/edx)
*   [edx-analytics-pipeline GitHub repository](https://github.com/edx/edx-analytics-pipeline)
*   [edx-analytics-data-api GitHub repository](https://github.com/edx/edx-analytics-data-api)
*   [edx-analytics-dashboard GitHub repository](https://github.com/edx/edx-analytics-dashboard)

#### Canvas LMS GitHub Repository
*   [Canvas LMS (Open)](https://github.com/instructure/canvas-lms)

#### Relevant e-Learning Standards
*   [Common Education Data Standards (CEDS)](https://ceds.ed.gov/whatIsCEDS.aspx)
*   [Caliper Analytics](https://www.imsglobal.org/activity/caliper)
    *   [IMS Caliper Certified Providers](https://www.imsglobal.org/cc/statuschart/caliper-analytics)
    *   [Caliper Analytics Implementation Guide](https://www.imsglobal.org/caliper/caliperv1p0/ims-caliper-analytics-implementation-guide)
*   [Learning Tools Interoperability (LTI) Standard](https://www.imsglobal.org/activity/learning-tools-interoperability)
    *   [How LTI Works](https://www.imsglobal.org/basic-overview-how-lti-works)

#### Unizin - A consortium of universities that use Canvas and develop data warehouse and ecosystem
*   [Unizin Common Data Model](http://unizin.org/2017/09/13/solving-the-learning-data-puzzle-the-unizin-common-data-model/)
*   [Unizin Community Portal](https://community.unizin.org/)
*   [Learning Analytics Community of Practice Archive](https://drive.google.com/drive/folders/0B_XZN-ZzbegHS21sRHprR1VkR1U?usp=sharing) - Presentation Archive for Unizin LA CoP. Shows scope of university development Canvas related development projects.

#### Learning Analytics Dashboards
*   [LTI Integration + Caliper MediaEvent Metric Profile (Dashboard)](https://www.imsglobal.org/ims-app-note-lti-integration-caliper-mediaevent-metric-profile)