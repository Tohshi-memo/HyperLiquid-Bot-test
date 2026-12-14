# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T17:52:31.828849+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0072` n `13`; crypto_alt avg `-0.1502` n `240`; crypto_major avg `-0.1846` n `8`; equity avg `0.0926` n `169`; fx avg `0.0044` n `6`; index avg `0.0221` n `27`; metal avg `0.0442` n `21`; unknown avg `0.4281` n `1277`
- 1h: commodity avg `0.0677` n `13`; crypto_alt avg `0.0644` n `240`; crypto_major avg `0.2738` n `8`; equity avg `-0.3731` n `169`; fx avg `-0.0244` n `6`; index avg `-0.0315` n `27`; metal avg `-0.0102` n `21`; unknown avg `0.492` n `1263`
- 4h: commodity avg `0.0068` n `13`; crypto_alt avg `-1.3942` n `240`; crypto_major avg `-1.0545` n `8`; equity avg `-0.7845` n `169`; fx avg `-0.0852` n `6`; index avg `-0.1024` n `27`; metal avg `-0.5496` n `21`; unknown avg `-0.1873` n `1251`
- 24h: commodity avg `-0.0441` n `13`; crypto_alt avg `-1.3144` n `240`; crypto_major avg `-1.4808` n `8`; equity avg `-1.5443` n `169`; fx avg `-0.1122` n `6`; index avg `-0.1262` n `27`; metal avg `-0.841` n `21`; unknown avg `1.0543` n `1019`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1743`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.118`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
