In this page we review the main parameters of the Super4PCS algorithm, and how to use them properly to efficiently register point-clouds. We also list and describe difficult configurations that may arise sometime, how to detect them and sort them out.

To get the exhaustive list of Super4PCS parameters, run

    ./Super4PCS -h

In the current version, you should get

    Usage: ./Super4PCS -i input1 input2
    	[ -o overlap (0.20) ]
    	[ -d delta (5.00) ]
    	[ -n n_points (200) ]
    	[ -a norm_diff (90.000000) ]
    	[ -c max_color_diff (150.000000) ]
    	[ -t max_time_seconds (10) ]
    	[ -r result_file_name (output.obj) ]
    	[ -x (use 4pcs: false by default) ]

Each parameter is described by its string identifiers, followed by the default value between (). Note that all parameters string must be followed by a value, except -x, the option to use 4PCS instead of Super4PCS. 

**Note for 4PCS users:**
>Super4PCS comes with exactly the same interface than 4PCS. So you can use the same settings, you should get similar results. 
>In case you need it, Super4PCS also includes the original 4PCS procedure. You can call it by adding -x to your command line.

## Playing with parameters
### Parameters overview
To be completed soon

### Overlap estimation (-o)
To be completed soon

### Number of samples (-n)
To be completed soon

### Registration accuracy (-d)
To be completed soon

## Dealing with difficult cases
To be completed soon