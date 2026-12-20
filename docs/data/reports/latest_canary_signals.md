# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T05:37:41.088487+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2084` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0026` n `13`; crypto_alt avg `-0.0154` n `240`; crypto_major avg `-0.0076` n `8`; equity avg `-0.0145` n `170`; fx avg `-0.0005` n `6`; index avg `0.001` n `27`; metal avg `-0.0012` n `21`; unknown avg `1.1106` n `1282`
- 1h: commodity avg `-0.0013` n `13`; crypto_alt avg `-0.2828` n `240`; crypto_major avg `-0.3049` n `8`; equity avg `-0.0193` n `170`; fx avg `-0.0036` n `6`; index avg `0.0054` n `27`; metal avg `0.0008` n `21`; unknown avg `-0.3649` n `1266`
- 4h: commodity avg `-0.0144` n `13`; crypto_alt avg `-0.8742` n `240`; crypto_major avg `-1.2205` n `8`; equity avg `-0.2299` n `170`; fx avg `-0.0323` n `6`; index avg `-0.0121` n `27`; metal avg `-0.0314` n `21`; unknown avg `0.6508` n `1250`
- 24h: commodity avg `0.0066` n `13`; crypto_alt avg `-0.8962` n `240`; crypto_major avg `-0.9106` n `8`; equity avg `-0.3358` n `170`; fx avg `-0.0328` n `6`; index avg `-0.0279` n `27`; metal avg `-0.0397` n `21`; unknown avg `5.242` n `926`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
