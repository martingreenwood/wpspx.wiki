An example of how to get the data for a single show

    // grab the show $spektrix_id would be the Spektrix show ID from the post meta
    $spectrix_id = get_post_meta($post->ID,'_spectrix_id',true);
    $show = new Show($spectrix_id);

    // grab the performances from that show
    $performances = $show->get_performances();

    // see the results
    var_dump($performances)

You could check if they are in the future

    // in the future
    !is_in_past($performances);

    // in the past
    is_in_past($performances);

You may want to get the price list

    $show->get_price_lists();

