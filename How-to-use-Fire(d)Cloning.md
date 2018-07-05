# Before launching Fire(d)Cloning:
Fire(d)Cloning requires three files:
* `enzymes.txt` contains the list of enzymes available for the cloning. For more information on this file, see the corresponding wiki page [here](https://github.com/gaelfortin/lab/wiki/How-to-change-restriction-enzymes-list).
* `insert.txt` contains **only** the sequence of the plasmid from which you want to extract a fragment, written on the first line of the file, **without** line break. Here is an example of what `insert.txt` could contains:

      ttttacggttcctggccttttgctggccttttgctcacatgttctttcctgcgttatcccctgattctgtggataaccgtattaccgccatgcat
* `backbones.txt`contains the list of backbones you want to test for the cloning. You can add as much backbones as you want but need to respect a few rules: the first line for each backbone must be is name, and the second line is sequence (without a line breaker if it is the last one). Here is an example of what `backbones.txt`could look like:

       Name_of_backbone1
       TTAGCCCCAAAGTTGATGAAACGGTAAAGTTGATGAAACGGTTAGCCCCAAAGTTGATGAAACGGT
       Name_of_backbone2
       cggaacaggagagcgcacgagggagcttccagggggaaacgcctggtatctttatagtcctgtcgggtttcgccacctctgacttgagcgtcgatttttgtgat
       Name_of_backbone3
       cctgaggcggaaagaaccagctgtggaatgtgtgtcagttagggtgtggaaagtccccaggctccccagcaggcagaagtatgcaaagcatgcatctcaattagtcag

_Sequences can be in upper or lower cases._



# Starting Fire(d)Cloning:
Just double-click on FireCloning.exe and wait until the binaries are extracted (may take a few seconds). Then start to prepare the cloning.

# Preparing the cloning: indicating relevant positions to Fire(d)Cloning
Fire(d)Cloning requires 4 positions for each sequence. Theses positions allow the software to look and compare enzymes to clone the insert in one of the backbones tested. Depending on if you are cloning with and without removing a fragment from the backbone, the positions given vary. Fire(d)Cloning will ask for each backbone if you want or not to remove a fragment from it.

## Relevant positions when removing a fragment
In this case, you need to provide:
* Frame1: beginning of the region from which to clone the insert (if backbone), or beginning of the region to clone (for the insert).
* Frame2: end of this region.
* Keep1: beginning of the fragment to remove from the backbone, or beginning of the region of the insert that need to be cloned.
* Keep2: end of this region.

Scheme explaining the asked positions:

![Normal cloning scheme](http://oi63.tinypic.com/iwn336.jpg)


## Relevant positions when inserting the fragment in a backbone
In this case, you need to provide only 2 positions: frame1 and frame2.


**You can review the positions you provided at the end of the process but will have to restart the program if one of them is false.**

# Two-enzyme cloning
After providing the asked positions, the cloning analysis begins. Fire(d)Cloning first gives you a complete analysis of restriction enzymes cutting in each sequence (insert and backbones) that can be useful in case no one-step cloning is possible. Then, for each backbone, Fire(d)Cloning outputs different information:

![Results cloning](http://oi66.tinypic.com/wtda9d.jpg)


# One-enzyme cloning
The results of the two-enzyme-cloning may not suit. Thus, Fire(d)Cloning propose a second type of cloning: clonings requiring a single enzyme to digest both insert and backbone (in this case, the use of additional phosphatase is required). 

After asking if you need to remove a fragment before adding the insert to the vector, Fire(d)Cloning will display the available enzymes for this type of cloning (a `set()` output means that no enzyme is available).

# Perform your cloning!
You can then perform one of the available clonings, after checking the buffer compatibility of the enzymes and the results of the cloning (ORFs frameshifts are not verified by Fire(d)Cloning).

**Fire(d)Cloning now output all relevant information from the cloning analysis into a `report.txt` file located in the same folder than the software. This report will NOT be erased between each cloning.**

If you want to verify a construction obtained after a cloning, you can use DigestMayo, available [here](https://github.com/gaelfortin/lab/tree/master/DigestMayo).