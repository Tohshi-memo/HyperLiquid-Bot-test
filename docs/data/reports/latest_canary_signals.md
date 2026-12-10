# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T02:37:25.691107+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3497` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0018` n `13`; crypto_alt avg `0.2075` n `240`; crypto_major avg `0.1585` n `8`; equity avg `0.2984` n `169`; fx avg `-0.0059` n `6`; index avg `0.0196` n `27`; metal avg `0.1046` n `21`; unknown avg `0.465` n `1276`
- 1h: commodity avg `0.1091` n `13`; crypto_alt avg `0.187` n `240`; crypto_major avg `-0.1525` n `8`; equity avg `-0.1677` n `169`; fx avg `-0.0248` n `6`; index avg `0.017` n `27`; metal avg `0.0131` n `21`; unknown avg `2.9848` n `1258`
- 4h: commodity avg `-0.1724` n `13`; crypto_alt avg `-0.6212` n `240`; crypto_major avg `-1.5692` n `8`; equity avg `-2.1469` n `169`; fx avg `-0.0172` n `6`; index avg `-0.2195` n `27`; metal avg `-0.6649` n `21`; unknown avg `8.6624` n `1196`
- 24h: commodity avg `-0.3564` n `13`; crypto_alt avg `1.1476` n `240`; crypto_major avg `2.9487` n `8`; equity avg `1.9422` n `169`; fx avg `0.0561` n `6`; index avg `0.0785` n `27`; metal avg `0.1653` n `21`; unknown avg `152.1584` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1506`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1279`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
