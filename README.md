SOC Performance Metrics for Splunk

**Download:** [soc_performance_metrics_for_splunk-1.1.0.tgz](https://github.com/zmour/soc_performance_metrics_for_splunk/releases/latest)
==================================

Dashboards a SOC manager needs from Splunk Enterprise Security, without exporting data to a spreadsheet:
how fast findings are picked up and closed, whether SLAs are met, how big and how old the backlog is, who carries
the load, and which detections to tune first. ES 7 and ES 8, Splunk Enterprise and Splunk Cloud Platform.
Zero configuration.

- SOC performance: findings, median time to acknowledge (first status change or assignment) and to resolve
  (Closed or Resolved), acknowledgement and resolution SLA compliance per urgency, open backlog and backlog age,
  analyst workload, open findings past their resolution SLA. Urgency filter.
- Detection tuning: per detection, volume, false-positive rate (ES 8 disposition), median time to resolve, analyst
  hours spent and a tuning score (volume x (0.5 + false-positive rate)).
- Trends: a nightly search appends the day's figures to the soc_daily_metrics lookup, for months of history at no
  search cost.
- SLA targets per urgency in the soc_sla_targets lookup (acknowledge minutes, resolve hours).
- `soc_lifecycle` macro: one row per finding with created, first_touch, closed_time, tta_min, ttr_h, is_open,
  ack_breach, resolve_breach, false_positive - reuse it in your own searches.
- Weekly report search (disabled): add an e-mail or Microsoft Teams action.

Built on the ES macros `notable` and `incident_review` (change soc_findings / soc_review_history if needed).
Large environments: the lifecycle join covers up to 50,000 reviewed findings per search window.

Support: ali.zemour@gmail.com

## License

Apache-2.0. Bundled libraries keep their own license.
