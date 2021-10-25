## How it works

The current setup for live-stream charts/chunking works using a `LiveWf` from `taped`. The user provides the functions they would like to see charts for, as well as the chk_size, chk_step, and interval_length in the configs. A dictionary is used to store the results of applying the set of functions to the recorded sound, with each key-value pair being (function, deque). When the start button is pressed, a while loop is entered, each iteration of which updates the chart. First, the dictionary is updated with the `chks_for_live` function, which slices the LiveWf for the new segment, and then applies the set of functions to the chunks. Next, using an `st.beta_container` within an `st.empty` object, a `matplotlib` graphic is created and passed to `st.pyplot`. Then the bounds for the frames that have occurred during that iteration of the loop are calculated, and are then used as the next segment of the waveform for the next iteration of the loop. When the stop button is pressed, the LiveWf is stopped. 


## Where is it slow

With the current setup for live-stream charts/chunking, this diagnosis shows how long each aspect of the process takes. As you can see in the table, the slowest aspects of the process are getting the new segment of the waveform from `LiveWf`, plotting the data for each chunk in `matplotlib`, and plotting the matplotlib figure with `st.pyplot`. The total length of this loop is how frequently the live chart can update, which translates to how smooth the plot will be. If the total length of the loop was closer to half a second, then the live plotting would work much, much better. 

| Event | Time |
| ------ | ------ |
| Start loop | 0.017 |
| Get new wf segment | 1.174 |  
| Get new chunks | 1.178 | 
| Apply functions | 1.190 | 
| Create plot ticks | 1.190 | 
| Create plot | 1.271 | 
| Plot chunk data | 1.617 | 
| Plot figure with st.pyplot | 2.890 | 
| Finish loop | 2.890 | 

## Ideas to improve

In terms of improving the time for each loop, here are some of my ideas:
- Looking at other plotting packages that make be more efficient (both in the context of creating the figure and streamlit plotting the figure)
  - streamlit's base plotting functions are built on `altair`, so that may be the best plotting package to use for this situation
- Looking at using matplotlib animation with streamlit
  - https://discuss.streamlit.io/t/how-to-animate-a-line-chart/164
  - https://discuss.streamlit.io/t/matplotlib-animation-in-streamlit-through-html-js/5587
  - https://discuss.streamlit.io/t/matplotlib-animation-funcanimation-support/8949/9
- Looking at what causes the LiveWf slicing to take that much time. It is possible that much of that time is spent waiting for the data it is supposed to be slicing to exist (i.e. the call on the slice has an end frame that has not been recorded by the LiveWf yet, so there is delay until that frame does exist), so fixing that issue may resolve things.