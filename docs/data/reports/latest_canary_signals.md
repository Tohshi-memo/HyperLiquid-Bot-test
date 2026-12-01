# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T16:07:31.878322+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0105` n `13`; crypto_alt avg `0.4798` n `240`; crypto_major avg `0.2145` n `8`; equity avg `0.306` n `168`; fx avg `-0.0118` n `6`; index avg `0.0348` n `27`; metal avg `-0.0447` n `21`; unknown avg `3.7239` n `1242`
- 1h: commodity avg `0.0174` n `13`; crypto_alt avg `0.673` n `240`; crypto_major avg `0.2031` n `8`; equity avg `0.9603` n `168`; fx avg `0.0405` n `6`; index avg `0.0753` n `27`; metal avg `-0.1659` n `21`; unknown avg `21.1723` n `1248`
- 4h: commodity avg `0.9116` n `13`; crypto_alt avg `0.4053` n `240`; crypto_major avg `-0.3619` n `8`; equity avg `0.7084` n `168`; fx avg `-0.0771` n `6`; index avg `0.0461` n `27`; metal avg `-0.444` n `21`; unknown avg `58.365` n `1246`
- 24h: commodity avg `0.8852` n `13`; crypto_alt avg `4.1627` n `240`; crypto_major avg `3.4908` n `8`; equity avg `3.338` n `168`; fx avg `0.0619` n `6`; index avg `0.2761` n `27`; metal avg `-0.0495` n `21`; unknown avg `44.9611` n `1120`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0555`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.051`, n `668`, weak_sample_signal
