This example shows you how to initially load the show data

    <?php
        $shows = Show::find_all_in_future();
        $wp_shows = get_wp_shows_from_spektrix_shows($shows);
        $shows = filter_published($shows,$wp_shows);

This example shows you how to load shows for this week

    <?php
        $shows = Show::this_week();
        $wp_shows = get_wp_shows_from_spektrix_shows($shows);
        $shows = filter_published($shows,$wp_shows);

This example shows you how to load shows for the next six weeks

    <?php
        $shows = Show::six_weeks();
        $wp_shows = get_wp_shows_from_spektrix_shows($shows);
        $shows = filter_published($shows,$wp_shows);