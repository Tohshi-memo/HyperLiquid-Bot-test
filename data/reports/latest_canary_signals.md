# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T20:37:33.349793+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0214` n `13`; crypto_alt avg `-0.0213` n `240`; crypto_major avg `0.0415` n `8`; equity avg `0.1458` n `170`; fx avg `0.0043` n `6`; index avg `0.0095` n `27`; metal avg `-0.0074` n `21`; unknown avg `29.5399` n `1281`
- 1h: commodity avg `0.0838` n `13`; crypto_alt avg `-0.1858` n `240`; crypto_major avg `-0.1576` n `8`; equity avg `0.2903` n `170`; fx avg `-0.0054` n `6`; index avg `0.0132` n `27`; metal avg `-0.0036` n `21`; unknown avg `29.8468` n `1247`
- 4h: commodity avg `0.0411` n `13`; crypto_alt avg `0.4917` n `240`; crypto_major avg `0.3444` n `8`; equity avg `0.597` n `170`; fx avg `0.0073` n `6`; index avg `0.0227` n `27`; metal avg `0.0467` n `21`; unknown avg `25.4125` n `1247`
- 24h: commodity avg `-0.0037` n `13`; crypto_alt avg `-0.0489` n `240`; crypto_major avg `-0.4401` n `8`; equity avg `0.7194` n `170`; fx avg `-0.0431` n `6`; index avg `0.0661` n `27`; metal avg `-0.3434` n `21`; unknown avg `10.4152` n `1109`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1204`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1164`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0845`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0834`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0824`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `669`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0774`, n `669`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0739`, n `669`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.073`, n `669`, weak_sample_signal
