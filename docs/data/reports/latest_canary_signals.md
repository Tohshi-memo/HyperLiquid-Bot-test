# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T21:07:39.077974+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.82` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0375` n `13`; crypto_alt avg `0.0841` n `240`; crypto_major avg `0.1347` n `8`; equity avg `0.0836` n `206`; fx avg `-0.0007` n `6`; index avg `0.0098` n `27`; metal avg `-0.006` n `21`; unknown avg `0.475` n `1210`
- 1h: commodity avg `-0.036` n `13`; crypto_alt avg `0.1545` n `240`; crypto_major avg `0.0005` n `8`; equity avg `0.2277` n `206`; fx avg `0.0067` n `6`; index avg `0.0246` n `27`; metal avg `0.0063` n `21`; unknown avg `0.8481` n `1210`
- 4h: commodity avg `0.1425` n `13`; crypto_alt avg `0.4242` n `240`; crypto_major avg `0.2328` n `8`; equity avg `0.7047` n `206`; fx avg `0.0227` n `6`; index avg `0.0652` n `27`; metal avg `0.0583` n `21`; unknown avg `0.9846` n `1192`
- 24h: commodity avg `-0.8071` n `13`; crypto_alt avg `-2.6078` n `240`; crypto_major avg `-2.0486` n `8`; equity avg `-0.815` n `206`; fx avg `0.0685` n `6`; index avg `-0.0213` n `27`; metal avg `-0.45` n `21`; unknown avg `11.2984` n `941`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1294`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1222`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1129`, n `669`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1123`, n `669`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1055`, n `669`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0982`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0961`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0948`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0934`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0914`, n `669`, weak_sample_signal
