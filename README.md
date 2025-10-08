# utl-monarch-altair-personal-slc-inserting-smart-line-breaks-in-a-long-block-of-text
Monarch altair personal slc inserting smart line breaks in a long block of text
    %let pgm=utl-monarch-altair-personal-slc-inserting-smart-line-breaks-in-a-long-block-of-text;

    %stop_submission;

    Monarch altair personal slc inserting smart line breaks in a long block of text

    github
    https://github.com/rogerjdeangelis/utl-monarch-altair-personal-slc-inserting-smart-line-breaks-in-a-long-block-of-text

    community.altair
    https://community.altair.com/discussion/comment/5674?tab=all#Comment_5674?utm_source=community-search&utm_medium=organic-search&utm_term=monarch+excel

    /*                   _
    (_)_ __  _ __  _   _| |_
    | | `_ \| `_ \| | | | __|
    | | | | | |_) | |_| | |_
    |_|_| |_| .__/ \__,_|\__|
            |_|
    */

    %utlfkil(%sysfunc(pathname(WPSWBHTM)));
    &_init_;

    data have;
    length line $110;
    input;
    line=_infile_;
    cards4;
    The quick brown fox jumped over the lazy dog. Today is the first day of the rest of your life.
    Mary had a little lamb it fleece was white as snow and every where that may went the lamb was sure to go.
    A place to ask questions about Altair products or solutions and receive help from community members or Altair employees.
    ;;;;
    run;quit;

    /*
     _ __  _ __ ___   ___ ___  ___ ___
    | `_ \| `__/ _ \ / __/ _ \/ __/ __|
    | |_) | | | (_) | (_|  __/\__ \__ \
    | .__/|_|  \___/ \___\___||___/___/
    |_|
    */

    %utlfkil(d:/txt/line.txt); /*--- in case you rerun ---*/
    %utlfkil(%sysfunc(pathname(WPSWBHTM)));
    &_init_;

    ods listing file="d:/txt/line.txt";
    proc report data=have missing out=lines noheader;
         col line;
         define line / display width=44 flow;
         run;quit;
    ods listing close;

    /*           _               _
      ___  _   _| |_ _ __  _   _| |_
     / _ \| | | | __| `_ \| | | | __|
    | (_) | |_| | |_| |_) | |_| | |_
     \___/ \__,_|\__| .__/ \__,_|\__|
                    |_|
    */

    d:/txt/line.txt

    The quick brown fox jumped over the lazy
    dog. Today is the first day of the rest of
    your life.
    Mary had a little lamb it fleece was white
    as snow and every where that may went the
    lamb was sure to go.
    A place to ask questions about Altair
    products or solutions and receive help from
    community members or Altair

    /*              _
      ___ _ __   __| |
     / _ \ `_ \ / _` |
    |  __/ | | | (_| |
     \___|_| |_|\__,_|

    */
