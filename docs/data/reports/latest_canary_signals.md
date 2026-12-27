# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T05:22:34.610090+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0039` n `13`; crypto_alt avg `0.0957` n `240`; crypto_major avg `0.0404` n `8`; equity avg `-0.0019` n `206`; fx avg `0.0111` n `6`; index avg `-0.0005` n `27`; metal avg `0.0024` n `21`; unknown avg `0.8564` n `1365`
- 1h: commodity avg `-0.0059` n `13`; crypto_alt avg `-0.0574` n `240`; crypto_major avg `-0.1245` n `8`; equity avg `-0.02` n `206`; fx avg `0.0113` n `6`; index avg `0.0004` n `27`; metal avg `0.0082` n `21`; unknown avg `0.9127` n `1349`
- 4h: commodity avg `-0.0243` n `13`; crypto_alt avg `0.0585` n `240`; crypto_major avg `-0.091` n `8`; equity avg `0.0559` n `206`; fx avg `-0.0192` n `6`; index avg `-0.0045` n `27`; metal avg `0.0233` n `21`; unknown avg `134.8708` n `1217`
- 24h: commodity avg `-0.0892` n `13`; crypto_alt avg `-0.6539` n `240`; crypto_major avg `0.3523` n `8`; equity avg `0.5672` n `203`; fx avg `-0.0411` n `6`; index avg `-0.0006` n `27`; metal avg `0.0479` n `21`; unknown avg `157.75` n `1021`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
