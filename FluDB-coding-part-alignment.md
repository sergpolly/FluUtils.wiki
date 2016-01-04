FluDB coding part alignment


Some notes on the `get_aligned_pos(sequence,primer,direction)` function that aligns primers to the ref-sequence.
This function returns the coordinates of the start and stop positions of the putative coding sequence in the reference frame of the provided sequence. So, given the length of the sequence `L`, start position can have negative coordinate value, while stop position can exceed `L` in its coordinate value. There are a couple of illustrations associated with that:
It is important to get precise coordinates as they are further used to construct the alignment of the putative coding sequences.
