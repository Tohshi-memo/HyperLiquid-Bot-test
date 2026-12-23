# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T19:22:27.779946+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5601` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0493` n `13`; crypto_alt avg `-0.3258` n `240`; crypto_major avg `-0.2761` n `8`; equity avg `-0.0328` n `196`; fx avg `0.004` n `6`; index avg `-0.003` n `27`; metal avg `-0.0246` n `21`; unknown avg `0.6345` n `1364`
- 1h: commodity avg `-0.0495` n `13`; crypto_alt avg `0.0219` n `240`; crypto_major avg `0.1291` n `8`; equity avg `0.2089` n `196`; fx avg `0.0073` n `6`; index avg `0.0142` n `27`; metal avg `0.0027` n `21`; unknown avg `0.722` n `1344`
- 4h: commodity avg `0.0298` n `13`; crypto_alt avg `1.1564` n `240`; crypto_major avg `1.8886` n `8`; equity avg `1.3224` n `196`; fx avg `0.0034` n `6`; index avg `0.0993` n `27`; metal avg `0.3285` n `21`; unknown avg `4.5322` n `1326`
- 24h: commodity avg `-0.8489` n `13`; crypto_alt avg `2.7593` n `240`; crypto_major avg `3.1292` n `8`; equity avg `1.2671` n `194`; fx avg `-0.0764` n `6`; index avg `0.1386` n `27`; metal avg `0.2765` n `21`; unknown avg `4.9046` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1648`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
