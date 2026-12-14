# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T13:22:27.999086+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0178` n `13`; crypto_alt avg `0.0785` n `240`; crypto_major avg `0.1977` n `8`; equity avg `-0.106` n `169`; fx avg `-0.0002` n `6`; index avg `-0.0109` n `27`; metal avg `-0.013` n `21`; unknown avg `0.1774` n `1275`
- 1h: commodity avg `-0.0419` n `13`; crypto_alt avg `0.2522` n `240`; crypto_major avg `-0.0422` n `8`; equity avg `-0.2785` n `169`; fx avg `-0.0048` n `6`; index avg `-0.0044` n `27`; metal avg `0.0328` n `21`; unknown avg `0.5122` n `1261`
- 4h: commodity avg `-0.1847` n `13`; crypto_alt avg `-0.1027` n `240`; crypto_major avg `-0.0849` n `8`; equity avg `-0.7063` n `169`; fx avg `-0.0395` n `6`; index avg `-0.0559` n `27`; metal avg `0.0988` n `21`; unknown avg `0.4251` n `1247`
- 24h: commodity avg `0.0042` n `13`; crypto_alt avg `-0.4013` n `240`; crypto_major avg `-0.6621` n `8`; equity avg `-1.1375` n `169`; fx avg `-0.0235` n `6`; index avg `-0.0819` n `27`; metal avg `-0.4449` n `21`; unknown avg `1.1462` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1177`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1063`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
