- Idea: secondary tag explore
    - What are the most popular tags for images tagged "foo", e.g. "cat"?
    ```sql
    select tag_name, count(image_id) as imgcount, tag_id from tags_for_images_prob60_v2
    where general >= 0.5 and image_id in (select image_id from image_tag where tag_id=510 and prob >=0.6)
    group by 1 order by imgcount  desc limit 26
    ```
    - "cat" is tag_id 510
    - limit 26 because the first entry will be "cat"

- tag cloud
https://pypi.org/project/wordcloud/
https://amueller.github.io/word_cloud/auto_examples/simple.html#sphx-glr-auto-examples-simple-py

```python
# Word Cloud Generator using Tkinter

import tkinter as tk
from tkinter import filedialog
from wordcloud import WordCloud
import matplotlib.pyplot as plt

def generate_word_cloud():
    # Open file dialog to select a text file
    file_path = filedialog.askopenfilename(filetypes=[("Text files", "*.txt")])
    if file_path:
        with open(file_path, 'r') as file:
            text = file.read()
        
        # Generate word cloud
        wordcloud = WordCloud(width=800, height=400, background_color='white').generate(text)
        
        # Display the word cloud
        plt.figure(figsize=(10, 5))
        plt.imshow(wordcloud, interpolation='bilinear')
        plt.axis('off')
        plt.show()

# Create the main window
root = tk.Tk()
root.title("Word Cloud Generator")

# Create a button to generate word cloud
generate_button = tk.Button(root, text="Generate Word Cloud", command=generate_word_cloud)
generate_button.pack(pady=20)

# Run the application
root.mainloop()
```

- how else might explore tags?
