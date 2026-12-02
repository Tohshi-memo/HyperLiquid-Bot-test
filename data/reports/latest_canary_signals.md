# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T18:52:33.604869+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.2607` n `13`; crypto_alt avg `0.1453` n `240`; crypto_major avg `0.1862` n `8`; equity avg `0.1945` n `168`; fx avg `-0.0088` n `6`; index avg `0.0126` n `27`; metal avg `-0.0073` n `21`; unknown avg `6.3077` n `1245`
- 1h: commodity avg `0.2462` n `13`; crypto_alt avg `-0.3712` n `240`; crypto_major avg `-0.228` n `8`; equity avg `-0.0996` n `168`; fx avg `0.0034` n `6`; index avg `-0.0178` n `27`; metal avg `0.052` n `21`; unknown avg `2.0172` n `1237`
- 4h: commodity avg `-0.0149` n `13`; crypto_alt avg `-1.1913` n `240`; crypto_major avg `-0.8827` n `8`; equity avg `-0.4054` n `168`; fx avg `-0.052` n `6`; index avg `-0.0281` n `27`; metal avg `-0.1128` n `21`; unknown avg `5.4223` n `1215`
- 24h: commodity avg `0.3561` n `13`; crypto_alt avg `-1.5856` n `240`; crypto_major avg `-1.8765` n `8`; equity avg `-0.1772` n `168`; fx avg `-0.067` n `6`; index avg `0.0107` n `27`; metal avg `0.7229` n `21`; unknown avg `5.8056` n `1098`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0573`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0531`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0528`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0505`, n `668`, weak_sample_signal
