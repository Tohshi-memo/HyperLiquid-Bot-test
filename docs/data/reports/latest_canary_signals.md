# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T13:52:26.825367+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0153` n `13`; crypto_alt avg `-0.1727` n `239`; crypto_major avg `-0.0275` n `8`; equity avg `0.0526` n `168`; fx avg `0.001` n `6`; index avg `0.0098` n `27`; metal avg `-0.0048` n `21`; unknown avg `130.8736` n `1265`
- 1h: commodity avg `0.2977` n `13`; crypto_alt avg `-0.6241` n `239`; crypto_major avg `-0.8805` n `8`; equity avg `-0.5447` n `168`; fx avg `-0.0445` n `6`; index avg `-0.0382` n `27`; metal avg `-0.1425` n `21`; unknown avg `1.9476` n `1259`
- 4h: commodity avg `0.584` n `13`; crypto_alt avg `-0.3298` n `239`; crypto_major avg `-0.4206` n `8`; equity avg `0.7728` n `168`; fx avg `-0.0498` n `6`; index avg `0.0604` n `27`; metal avg `0.023` n `21`; unknown avg `0.4003` n `1249`
- 24h: commodity avg `0.4398` n `13`; crypto_alt avg `2.7216` n `239`; crypto_major avg `2.7682` n `8`; equity avg `3.2988` n `168`; fx avg `0.011` n `6`; index avg `0.2369` n `27`; metal avg `0.1815` n `21`; unknown avg `46.8689` n `1121`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0637`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0501`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0459`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0445`, n `668`, weak_sample_signal
