# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T18:07:55.505260+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0445` n `13`; crypto_alt avg `-0.1502` n `240`; crypto_major avg `-0.0917` n `8`; equity avg `-0.0476` n `188`; fx avg `0.0104` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0192` n `21`; unknown avg `0.1071` n `1348`
- 1h: commodity avg `-0.0469` n `13`; crypto_alt avg `-0.3593` n `240`; crypto_major avg `-0.2324` n `8`; equity avg `0.0165` n `188`; fx avg `0.0094` n `6`; index avg `0.0039` n `27`; metal avg `-0.0958` n `21`; unknown avg `1.3593` n `1346`
- 4h: commodity avg `-0.0955` n `13`; crypto_alt avg `-0.9505` n `240`; crypto_major avg `-0.786` n `8`; equity avg `-0.9112` n `188`; fx avg `-0.0195` n `6`; index avg `-0.0294` n `27`; metal avg `0.0588` n `21`; unknown avg `0.6554` n `1334`
- 24h: commodity avg `0.8157` n `13`; crypto_alt avg `-1.448` n `240`; crypto_major avg `-0.5561` n `8`; equity avg `-3.0701` n `188`; fx avg `0.0827` n `6`; index avg `-0.2304` n `27`; metal avg `-0.3413` n `21`; unknown avg `0.4297` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1299`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1212`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
