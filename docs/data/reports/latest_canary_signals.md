# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T22:07:55.656320+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0132` n `13`; crypto_alt avg `0.2892` n `240`; crypto_major avg `0.2035` n `8`; equity avg `0.0431` n `206`; fx avg `0.0059` n `6`; index avg `0.002` n `27`; metal avg `0.0027` n `21`; unknown avg `0.3531` n `1345`
- 1h: commodity avg `0.0007` n `13`; crypto_alt avg `0.008` n `240`; crypto_major avg `-0.0986` n `8`; equity avg `0.0007` n `206`; fx avg `0.0092` n `6`; index avg `0.0011` n `27`; metal avg `0.0003` n `21`; unknown avg `46.5093` n `1345`
- 4h: commodity avg `0.0197` n `13`; crypto_alt avg `-0.1228` n `240`; crypto_major avg `-0.4027` n `8`; equity avg `0.2253` n `206`; fx avg `-0.0056` n `6`; index avg `0.0059` n `27`; metal avg `-0.0014` n `21`; unknown avg `2.3353` n `1211`
- 24h: commodity avg `-0.1258` n `13`; crypto_alt avg `-0.9094` n `240`; crypto_major avg `-1.426` n `8`; equity avg `-0.0106` n `203`; fx avg `0.0402` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0331` n `21`; unknown avg `111.4531` n `1041`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.098`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
