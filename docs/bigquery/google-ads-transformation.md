* [Home](https://docs.cloud.google.com/)
* [Documentation](https://docs.cloud.google.com/docs)
* [Data analytics](https://docs.cloud.google.com/docs/data)
* [BigQuery](https://docs.cloud.google.com/bigquery/docs)
* [Reference](https://docs.cloud.google.com/bigquery/quotas)

Send feedback



Stay organized with collections

Save and categorize content based on your preferences.

# Google Ads report transformation

This document describes how you can transform your reports for
Google Ads (formerly known as Google AdWords).

## Table mapping for Google Ads reports

When your Google Ads reports are transferred
to BigQuery, the reports are transformed into the following
BigQuery tables and views.

When you view the tables and views in BigQuery, the value for
customer\_id is your Google Ads customer ID.

The following sections categorize report transformations based on report
types and specialized datasets.

### Account reports

The following reports focus on high-level account performance, bidding
strategies, and budget management.

#### Account performance report

Google Ads API resource (v26.0.0):
:   [Customer](https://developers.google.com/google-ads/api/fields/v26/customer)

Google Ads tables:
:   p\_ads\_Customer\_customer\_id  
    p\_ads\_HourlyAccountConversionStats\_customer\_id  
    p\_ads\_AccountConversionStats\_customer\_id  
    p\_ads\_HourlyAccountStats\_customer\_id  
    p\_ads\_AccountNonClickStats\_customer\_id  
    p\_ads\_AccountBasicStats\_customer\_id  
    p\_ads\_AccountStats\_customer\_id

BigQuery views:
:   Customer\_customer\_id  
    HourlyAccountConversionStats\_customer\_id  
    AccountConversionStats\_customer\_id  
    HourlyAccountStats\_customer\_id  
    AccountNonClickStats\_customer\_id  
    AccountBasicStats\_customer\_id  
    AccountStats\_customer\_id

AdWords report (deprecated):
:   [Account Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/account-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_Customer\_customer\_id  
    p\_HourlyAccountConversionStats\_customer\_id  
    p\_AccountConversionStats\_customer\_id  
    p\_HourlyAccountStats\_customer\_id  
    p\_AccountNonClickStats\_customer\_id  
    p\_AccountBasicStats\_customer\_id  
    p\_AccountStats\_customer\_id

#### Bid goal performance report

Google Ads API resource (v26.0.0):
:   [Bidding Strategy](https://developers.google.com/google-ads/api/fields/v26/bidding_strategy)

Google Ads tables:
:   p\_ads\_BidGoal\_customer\_id  
    p\_ads\_BidGoalStats\_customer\_id  
    p\_ads\_HourlyBidGoalStats\_customer\_id  
    p\_ads\_BidGoalConversionStats\_customer\_id

BigQuery views:
:   BidGoal\_customer\_id  
    BidGoalStats\_customer\_id  
    HourlyBidGoalStats\_customer\_id  
    BidGoalConversionStats\_customer\_id

AdWords report (deprecated):
:   [Bid Goal Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/bid-goal-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_BidGoal\_customer\_id  
    p\_BidGoalStats\_customer\_id  
    p\_HourlyBidGoalStats\_customer\_id  
    p\_BidGoalConversionStats\_customer\_id

#### Budget performance report

Google Ads API resource (v26.0.0):
:   [Campaign Budget](https://developers.google.com/google-ads/api/fields/v26/campaign_budget)

Google Ads tables:
:   p\_ads\_Budget\_customer\_id  
    p\_ads\_BudgetStats\_customer\_id

BigQuery views:
:   Budget\_customer\_id  
    BudgetStats\_customer\_id

AdWords report (deprecated):
:   [Budget Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/budget-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_Budget\_customer\_id  
    p\_BudgetStats\_customer\_id

### Campaign reports

The following reports contain metrics for campaign-level performance and
location-based targeting.

#### Campaign location target report

Google Ads API resource (v26.0.0):
:   [Location View](https://developers.google.com/google-ads/api/fields/v26/location_view)

Google Ads tables:
:   p\_ads\_CampaignLocationTargetStats\_customer\_id  
    p\_ads\_LocationBasedCampaignCriterion\_customer\_id

BigQuery views:
:   CampaignLocationTargetStats\_customer\_id  
    LocationBasedCampaignCriterion\_customer\_id

AdWords report (deprecated):
:   [Campaign Location Target Report](https://developers.google.com/adwords/api/docs/appendix/reports/campaign-location-target-report)

BigQuery AdWords tables (deprecated):
:   p\_CampaignLocationTargetStats\_customer\_id  
    p\_LocationBasedCampaignCriterion\_customer\_id

#### Campaign performance report

Google Ads API resource (v26.0.0):
:   [Campaign](https://developers.google.com/google-ads/api/fields/v26/campaign)

Google Ads tables:
:   p\_ads\_Campaign\_customer\_id  
    p\_ads\_CampaignBasicStats\_customer\_id  
    p\_ads\_CampaignConversionStats\_customer\_id  
    p\_ads\_CampaignCrossDeviceStats\_customer\_id  
    p\_ads\_HourlyCampaignConversionStats\_customer\_id  
    p\_ads\_CampaignStats\_customer\_id  
    p\_ads\_HourlyCampaignStats\_customer\_id  
    p\_ads\_CampaignCrossDeviceConversionStats\_customer\_id  
    p\_ads\_CampaignCookieStats\_customer\_id

BigQuery views:
:   Campaign\_customer\_id  
    CampaignBasicStats\_customer\_id  
    CampaignConversionStats\_customer\_id  
    CampaignCrossDeviceStats\_customer\_id  
    HourlyCampaignConversionStats\_customer\_id  
    CampaignStats\_customer\_id  
    HourlyCampaignStats\_customer\_id  
    CampaignCrossDeviceConversionStats\_customer\_id  
    CampaignCookieStats\_customer\_id

AdWords report (deprecated):
:   [Campaign Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/campaign-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_Campaign\_customer\_id  
    p\_CampaignBasicStats\_customer\_id  
    p\_CampaignConversionStats\_customer\_id  
    p\_CampaignCrossDeviceStats\_customer\_id  
    p\_HourlyCampaignConversionStats\_customer\_id  
    p\_CampaignStats\_customer\_id  
    p\_HourlyCampaignStats\_customer\_id  
    p\_CampaignCrossDeviceConversionStats\_customer\_id  
    p\_CampaignCookieStats\_customer\_id

### Ad group reports

The following reports focus on metrics at the ad group level.

#### Ad group performance report

Google Ads API resource (v26.0.0):
:   [Ad Group](https://developers.google.com/google-ads/api/fields/v26/ad_group)

Google Ads tables:
:   p\_ads\_AdGroupStats\_customer\_id  
    p\_ads\_AdGroupBasicStats\_customer\_id  
    p\_ads\_AdGroupCrossDeviceStats\_customer\_id  
    p\_ads\_HourlyAdGroupConversionStats\_customer\_id  
    p\_ads\_HourlyAdGroupStats\_customer\_id  
    p\_ads\_AdGroupConversionStats\_customer\_id  
    p\_ads\_AdGroupCrossDeviceConversionStats\_customer\_id  
    p\_ads\_AdGroup\_customer\_id

BigQuery views:
:   AdGroupStats\_customer\_id  
    AdGroupBasicStats\_customer\_id  
    AdGroupCrossDeviceStats\_customer\_id  
    HourlyAdGroupConversionStats\_customer\_id  
    HourlyAdGroupStats\_customer\_id  
    AdGroupConversionStats\_customer\_id  
    AdGroupCrossDeviceConversionStats\_customer\_id  
    AdGroup\_customer\_id

AdWords report (deprecated):
:   [Adgroup Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/adgroup-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_AdGroupStats\_customer\_id  
    p\_AdGroupBasicStats\_customer\_id  
    p\_AdGroupCrossDeviceStats\_customer\_id  
    p\_HourlyAdGroupConversionStats\_customer\_id  
    p\_HourlyAdGroupStats\_customer\_id  
    p\_AdGroupConversionStats\_customer\_id  
    p\_AdGroupCrossDeviceConversionStats\_customer\_id  
    p\_AdGroup\_customer\_id

### Ad reports

The following reports are for individual ad performance.

#### Ad performance report

Google Ads API resource (v26.0.0):
:   [Ad Group Ad](https://developers.google.com/google-ads/api/fields/v26/ad_group_ad)

Google Ads tables:
:   p\_ads\_AdBasicStats\_customer\_id  
    p\_ads\_AdCrossDeviceStats\_customer\_id  
    p\_ads\_AdConversionStats\_customer\_id  
    p\_ads\_AdStats\_customer\_id  
    p\_ads\_AdCrossDeviceConversionStats\_customer\_id  
    p\_ads\_Ad\_customer\_id

BigQuery views:
:   AdBasicStats\_customer\_id  
    AdCrossDeviceStats\_customer\_id  
    AdConversionStats\_customer\_id  
    AdStats\_customer\_id  
    AdCrossDeviceConversionStats\_customer\_id  
    Ad\_customer\_id

AdWords report (deprecated):
:   [Ad Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/ad-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_AdBasicStats\_customer\_id  
    p\_AdCrossDeviceStats\_customer\_id  
    p\_AdConversionStats\_customer\_id  
    p\_AdStats\_customer\_id  
    p\_AdCrossDeviceConversionStats\_customer\_id  
    p\_Ad\_customer\_id

### Demographics reports

The following reports include performance data broken down by user demographic
characteristics.

#### Age range performance report

Google Ads API resource (v26.0.0):
:   [Age Range View](https://developers.google.com/google-ads/api/fields/v26/age_range_view)

Google Ads tables:
:   p\_ads\_AgeRange\_customer\_id  
    p\_ads\_AgeRangeBasicStats\_customer\_id  
    p\_ads\_AgeRangeStats\_customer\_id  
    p\_ads\_AgeRangeConversionStats\_customer\_id  
    p\_ads\_AgeRangeNonClickStats\_customer\_id

BigQuery views:
:   AgeRange\_customer\_id  
    AgeRangeBasicStats\_customer\_id  
    AgeRangeStats\_customer\_id  
    AgeRangeConversionStats\_customer\_id  
    AgeRangeNonClickStats\_customer\_id

AdWords report (deprecated):
:   [Age Range Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/age-range-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_AgeRange\_customer\_id  
    p\_AgeRangeBasicStats\_customer\_id  
    p\_AgeRangeStats\_customer\_id  
    p\_AgeRangeConversionStats\_customer\_id  
    p\_AgeRangeNonClickStats\_customer\_id

#### Gender performance report

Google Ads API resource (v26.0.0):
:   [Gender View](https://developers.google.com/google-ads/api/fields/v26/gender_view)

Google Ads tables:
:   p\_ads\_Gender\_customer\_id  
    p\_ads\_GenderBasicStats\_customer\_id  
    p\_ads\_GenderStats\_customer\_id  
    p\_ads\_GenderConversionStats\_customer\_id  
    p\_ads\_GenderNonClickStats\_customer\_id

BigQuery views:
:   Gender\_customer\_id  
    GenderBasicStats\_customer\_id  
    GenderStats\_customer\_id  
    GenderConversionStats\_customer\_id  
    GenderNonClickStats\_customer\_id

AdWords report (deprecated):
:   [Gender Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/gender-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_Gender\_customer\_id  
    p\_GenderBasicStats\_customer\_id  
    p\_GenderStats\_customer\_id  
    p\_GenderConversionStats\_customer\_id  
    p\_GenderNonClickStats\_customer\_id

#### Parental status performance report

Google Ads API resource (v26.0.0):
:   [Parental Status View](https://developers.google.com/google-ads/api/fields/v26/parental_status_view)

Google Ads tables:
:   p\_ads\_ParentalStatus\_customer\_id  
    p\_ads\_ParentalStatusBasicStats\_customer\_id  
    p\_ads\_ParentalStatusStats\_customer\_id  
    p\_ads\_ParentalStatusConversionStats\_customer\_id  
    p\_ads\_ParentalStatusNonClickStats\_customer\_id

BigQuery views:
:   ParentalStatus\_customer\_id  
    ParentalStatusBasicStats\_customer\_id  
    ParentalStatusStats\_customer\_id  
    ParentalStatusConversionStats\_customer\_id  
    ParentalStatusNonClickStats\_customer\_id

AdWords report (deprecated):
:   [Parental Status Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/parental-status-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_ParentalStatus\_customer\_id  
    p\_ParentalStatusBasicStats\_customer\_id  
    p\_ParentalStatusStats\_customer\_id  
    p\_ParentalStatusConversionStats\_customer\_id  
    p\_ParentalStatusNonClickStats\_customer\_id

### Keywords and search reports

The following reports cover keyword performance, search terms, and combined
paid and organic query data.

#### Keywords performance report

Google Ads API resource (v26.0.0):
:   [Keyword View](https://developers.google.com/google-ads/api/fields/v26/keyword_view)

Google Ads tables:
:   p\_ads\_Keyword\_customer\_id  
    p\_ads\_KeywordBasicStats\_customer\_id  
    p\_ads\_KeywordCrossDeviceStats\_customer\_id  
    p\_ads\_KeywordStats\_customer\_id  
    p\_ads\_KeywordCrossDeviceConversionStats\_customer\_id  
    p\_ads\_KeywordConversionStats\_customer\_id

BigQuery views:
:   Keyword\_customer\_id  
    KeywordBasicStats\_customer\_id  
    KeywordCrossDeviceStats\_customer\_id  
    KeywordStats\_customer\_id  
    KeywordCrossDeviceConversionStats\_customer\_id  
    KeywordConversionStats\_customer\_id

AdWords report (deprecated):
:   [Keywords Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/keywords-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_Keyword\_customer\_id  
    p\_KeywordBasicStats\_customer\_id  
    p\_KeywordCrossDeviceStats\_customer\_id  
    p\_KeywordStats\_customer\_id  
    p\_KeywordCrossDeviceConversionStats\_customer\_id  
    p\_KeywordConversionStats\_customer\_id

#### Paid organic query report

Google Ads API resource (v26.0.0):
:   [Paid Organic Search Term View](https://developers.google.com/google-ads/api/fields/v26/paid_organic_search_term_view)

Google Ads table:
:   p\_ads\_PaidOrganicStats\_customer\_id

BigQuery view:
:   PaidOrganicStats\_customer\_id

AdWords report (deprecated):
:   [Paid Organic Query Report](https://developers.google.com/adwords/api/docs/appendix/reports/paid-organic-query-report)

BigQuery AdWords table (deprecated):
:   p\_PaidOrganicStats\_customer\_id

#### Search query performance report

Google Ads API resource (v26.0.0):
:   [Search Term View](https://developers.google.com/google-ads/api/fields/v26/search_term_view)

Google Ads tables:
:   p\_ads\_SearchQueryStats\_customer\_id  
    p\_ads\_SearchQueryConversionStats\_customer\_id

BigQuery views:
:   SearchQueryStats\_customer\_id  
    SearchQueryConversionStats\_customer\_id

AdWords report (deprecated):
:   [Search Query Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/search-query-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_SearchQueryStats\_customer\_id  
    p\_SearchQueryConversionStats\_customer\_id

### Audience and targeting reports

The following reports are related to audience views, criteria, and managed
placements.

#### Audience performance report

Google Ads API resources (v26.0.0):
:   [Ad Group Audience View](https://developers.google.com/google-ads/api/fields/v26/ad_group_audience_view)  
    [Campaign Audience View](https://developers.google.com/google-ads/api/fields/v26/campaign_audience_view)

Google Ads tables:
:   `NULL`

BigQuery views:
:   Audience\_customer\_id  
    AudienceConversionStats\_customer\_id  
    AudienceNonClickStats\_customer\_id  
    AudienceBasicStats\_customer\_id  
    AudienceStats\_customer\_id

AdWords report (deprecated):
:   [Audience Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/audience-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_Audience\_customer\_id  
    p\_AudienceConversionStats\_customer\_id  
    p\_AudienceNonClickStats\_customer\_id  
    p\_AudienceBasicStats\_customer\_id  
    p\_AudienceStats\_customer\_id

#### Criteria performance report

Google Ads API resource (v26.0.0):
:   None

Google Ads tables:
:   `NULL`

BigQuery views:
:   Criteria\_customer\_id  
    CriteriaBasicStats\_customer\_id  
    CriteriaStats\_customer\_id  
    CriteriaConversionStats\_customer\_id  
    CriteriaNonClickStats\_customer\_id

AdWords report (deprecated):
:   [Criteria Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/criteria-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_Criteria\_customer\_id  
    p\_CriteriaBasicStats\_customer\_id  
    p\_CriteriaStats\_customer\_id  
    p\_CriteriaConversionStats\_customer\_id  
    p\_CriteriaNonClickStats\_customer\_id

#### Placement performance report

Google Ads API resource (v26.0.0):
:   [Managed Placement View](https://developers.google.com/google-ads/api/fields/v26/managed_placement_view)

Google Ads tables:
:   p\_ads\_PlacementBasicStats\_customer\_id  
    p\_ads\_PlacementNonClickStats\_customer\_id  
    p\_ads\_PlacementStats\_customer\_id  
    p\_ads\_Placement\_customer\_id  
    p\_ads\_PlacementConversionStats\_customer\_id

BigQuery views:
:   PlacementBasicStats\_customer\_id  
    PlacementNonClickStats\_customer\_id  
    PlacementStats\_customer\_id  
    Placement\_customer\_id  
    PlacementConversionStats\_customer\_id

AdWords report (deprecated):
:   [Placement Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/placement-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_PlacementBasicStats\_customer\_id  
    p\_PlacementNonClickStats\_customer\_id  
    p\_PlacementStats\_customer\_id  
    p\_Placement\_customer\_id  
    p\_PlacementConversionStats\_customer\_id

### Shopping and video reports

The following reports focus on specialized campaign channels.

#### Shopping performance report

Google Ads API resource (v26.0.0):
:   [Shopping Performance View](https://developers.google.com/google-ads/api/fields/v26/shopping_performance_view)

Google Ads tables:
:   p\_ads\_ShoppingProductConversionStats\_customer\_id  
    p\_ads\_ShoppingProductStats\_customer\_id

BigQuery views:
:   ShoppingProductConversionStats\_customer\_id  
    ShoppingProductStats\_customer\_id

AdWords report (deprecated):
:   [Shopping Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/shopping-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_ShoppingProductConversionStats\_customer\_id  
    p\_ShoppingProductStats\_customer\_id

#### Video performance report

Google Ads API resource (v26.0.0):
:   [Video](https://developers.google.com/google-ads/api/fields/v26/video)

Google Ads tables:
:   p\_ads\_VideoBasicStats\_customer\_id  
    p\_ads\_VideoConversionStats\_customer\_id  
    p\_ads\_VideoStats\_customer\_id  
    p\_ads\_Video\_customer\_id  
    p\_ads\_VideoNonClickStats\_customer\_id

BigQuery views:
:   VideoBasicStats\_customer\_id  
    VideoConversionStats\_customer\_id  
    VideoStats\_customer\_id  
    Video\_customer\_id  
    VideoNonClickStats\_customer\_id

AdWords report (deprecated):
:   [Video Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/video-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_VideoBasicStats\_customer\_id  
    p\_VideoConversionStats\_customer\_id  
    p\_VideoStats\_customer\_id  
    p\_Video\_customer\_id  
    p\_VideoNonClickStats\_customer\_id

### Geography and click reports

The following reports present detailed metrics on user geography and
click-level data.

#### Click performance report

Google Ads API resource (v26.0.0):
:   [Click View](https://developers.google.com/google-ads/api/fields/v26/click_view)

Google Ads table:
:   p\_ads\_ClickStats\_customer\_id

BigQuery view:
:   ClickStats\_customer\_id

AdWords report (deprecated):
:   [Click Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/click-performance-report)

BigQuery AdWords table (deprecated):
:   p\_ClickStats\_customer\_id

#### Geo performance report

Google Ads API resource (v26.0.0):
:   [Geographic View](https://developers.google.com/google-ads/api/fields/v26/geographic_view)

Google Ads tables:
:   p\_ads\_GeoConversionStats\_customer\_id  
    p\_ads\_GeoStats\_customer\_id

BigQuery views:
:   GeoConversionStats\_customer\_id  
    GeoStats\_customer\_id

AdWords report (deprecated):
:   [Geo Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/geo-performance-report)

BigQuery AdWords tables (deprecated):
:   p\_GeoConversionStats\_customer\_id  
    p\_GeoStats\_customer\_id

### Attribute and label tables

The following tables provide mapping information for attribute settings and
label assignments, such as CampaignLabel, AdGroupLabel, and AdGroupBidModifier.

#### Ad group bid modifier

Google Ads API resource (v26.0.0):
:   [Ad Group Bid Modifier](https://developers.google.com/google-ads/api/fields/v26/ad_group_bid_modifier)

Google Ads table:
:   AdGroupBidModifier

#### Ad group ad label

Google Ads API resource (v26.0.0):
:   [Ad Group Ad Label](https://developers.google.com/google-ads/api/fields/v26/ad_group_ad_label)

Google Ads table:
:   AdGroupAdLabel

#### Campaign label

Google Ads API resource (v26.0.0):
:   [Campaign Label](https://developers.google.com/google-ads/api/fields/v26/campaign_label)

Google Ads t