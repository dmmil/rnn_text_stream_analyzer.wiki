The system is already configured to run an example of novelty filtering in a text data stream. The program is launched by executing a script main.py . A GUI window will open, consisting of 3 main areas: 1 – basic tinctures, 2 and 3 – visualization of layers of RNN-1 and RNN-2, respectively.

![img](https://user-images.githubusercontent.com/63652471/204502902-be35652e-9d99-4dcc-a944-62fde4c5b3bd.png)

In area 2, you need to click the “BGN” button, and the program execution will begin. In the process of execution, text data in encoded form passes through RNN-1 and the dynamics of changes in weights is analyzed. When the novelty detection threshold is exceeded, data from RNN-1 is copied to RNN-2 and filtering is started. Filtered word associations representing novelty are output to the results_noveltyFiltering folder in a text file “results_xxxxxxxx.txt ”, where xxxxxxxx is the timestamp. At the end of processing the text stream, a graph with the history of the dynamics of changes in the weights of the synapses of the neural network system will also be displayed:
![img_2](https://user-images.githubusercontent.com/63652471/204502985-7f1d0aa2-c029-40bc-8d55-15c8f776ad71.png)
The detection threshold can be adjusted by the "detection border" parameter located in area 1 of the graphical interface (see figure). To speed up processing, you can disable the visualization of layers. To do this, set the draw_layers parameter to False in the settings_common.ini file before starting the program.

Initial data: The source data attached to the program implements the example from the article. They are located in the example_data_noveltyFiltering folder. There are two files located there: stream_text_data_encoded_to_SSPs.txt – pre-prepared binary data containing encoded information about word connections for 150 matrices with a size of 1200 connections (for processing on a logical field of 60x20 neurons). connections_dictionary.txt – a list of links encoded in this example. The .ini files of the program settings used to filter novelty.

Forecasting To run the prediction example, you need to replace the files settings_common.ini, settings_rnn1.ini and settings_rnn2.ini in the main directory with those in the example_data_forecasting folder, and then call main.py and click the “BGN” button in the RNN-1 window. The processing of a sequence of 50 sets of words with a dictionary size of 1000 will begin, in which the prediction will be launched at 35, 40 and 45 steps. The prediction results will be output to the results_forecasting folder in a text file “results_xxxxxxxx.txt ”, where xxxxxxxx is the timestamp. Metrics used to evaluate prediction accuracy include the percentage of misses (pe0) and the percentage of false positives (pe1).

Time delays (ΔT) and novelty detection errors at different detection thresholds (Thr) are presented in the table

![img_3](https://user-images.githubusercontent.com/63652471/204503045-bcc67937-b608-4263-a433-76d090219a64.png)
