# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T02:22:26.036801+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0014` n `13`; crypto_alt avg `-0.2492` n `239`; crypto_major avg `-0.1201` n `8`; equity avg `0.0127` n `168`; fx avg `-0.0046` n `6`; index avg `-0.0002` n `27`; metal avg `0.0045` n `20`; unknown avg `0.1831` n `1262`
- 1h: commodity avg `-0.0089` n `13`; crypto_alt avg `0.0914` n `239`; crypto_major avg `0.1591` n `8`; equity avg `0.1972` n `168`; fx avg `-0.0004` n `6`; index avg `0.0231` n `27`; metal avg `0.0395` n `20`; unknown avg `0.4004` n `1256`
- 4h: commodity avg `-0.0628` n `13`; crypto_alt avg `-0.1267` n `239`; crypto_major avg `-0.0573` n `8`; equity avg `0.2839` n `168`; fx avg `0.0096` n `6`; index avg `0.0304` n `27`; metal avg `0.0208` n `20`; unknown avg `0.9115` n `1230`
- 24h: commodity avg `0.088` n `13`; crypto_alt avg `-3.4669` n `239`; crypto_major avg `-1.6168` n `8`; equity avg `0.0423` n `168`; fx avg `0.0044` n `6`; index avg `-0.0092` n `27`; metal avg `0.0441` n `20`; unknown avg `1.0144` n `1061`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1496`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1321`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.129`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
