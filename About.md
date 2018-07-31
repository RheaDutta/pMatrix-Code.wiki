**Author:** [Rhea Dutta](https://github.com/RheaDutta)
**Collaborator:** [Akshith Gunasekaran](https://github.com/akshithg)

**Purpose:** This is the code that implements an encryption scheme that we propose in our paper ACSAC: Balancing Image Privacy and Usability with Thumbnail-Preserving Encryption (TPE).

**TPE:** TPE is a special case of format-preserving encryption that preserves only the thumbnail. So, the image is encrypted such that the thumbnail resembles the thumbnail of the original image. TPE ensures security, whilst maintaining usability through the thumbnail.

**What the program does:** 

The thumbnails that are created as a result of TPE must resemble the original thumbnail – so the sum of the pixels in every block must be preserved. Thus, this encryption scheme uses two steps to encrypt images - the substitution step and the permutation step. The substitution step ensures that the pixels that are substituted in place of the original pixels maintain the same sum, while the permutation step then shuffles the pixels in their respective blocks so as to encrypt the image. 

While this program does not encrypt the images explicitly (the JPEG implementation can be found here), it is a crucial component in proving the theory in the paper and does involve showing how the encryption scheme makes images secure. It has the following functions:

1. It generates probability matrices for a given pixel block. Here, we use the concept of Markov chains to model the probability of starting with a given image and ending up with any of its many possible encrypted states. After a certain number of runs through the algorithm, we expect to find a probability matrix of uniform distribution, i.e., it is almost impossible for an attacker to accurately predict what the original image looks like, based on its encrypted form.

2. It generates a reduced form of the probability matrix for easier analysis.

3. It finds the bounds on the mixing time for each of the aforementioned matrices. This bound tells us how many times a certain pixel block must be run through our encryption algorithm to yield matrices of uniform distribution.

**Running the program:** 

As of now, the program can only be run on Linux machines. To run the code in the terminal, please execute the following - 
`python run_exp.py`

**Changing the input:** 

To change the input, please do the following - 
1. Open the run_exp.py file on a text editor.

2. Right under the documentation of the file, a few modules have been imported. 
        -> Choose one of generate_matrix and pMatrix_main_mp.
        -> They have the same output.
        -> generate_matrix runs sequentially.
        -> pMatrix_main_mp uses multiprocessing.

3. Edit run_experiments() to choose which experiment to run.
    
4. Scroll to the bottom of the script. If you would like your results to be printed to the screen, change `must_print` to True. Otherwise, change it to False. In either case, the results will be stored in a file.
   
5. Change the input in find_input().



