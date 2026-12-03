# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T15:07:36.069920+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.6916` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0333` n `13`; crypto_alt avg `-0.278` n `240`; crypto_major avg `-0.1365` n `8`; equity avg `0.0177` n `168`; fx avg `-0.0067` n `6`; index avg `0.0123` n `27`; metal avg `-0.0472` n `21`; unknown avg `5.3784` n `1248`
- 1h: commodity avg `0.0787` n `13`; crypto_alt avg `0.5392` n `240`; crypto_major avg `0.255` n `8`; equity avg `1.0002` n `168`; fx avg `0.0098` n `6`; index avg `0.0854` n `27`; metal avg `0.0748` n `21`; unknown avg `162.5602` n `1254`
- 4h: commodity avg `-0.2053` n `13`; crypto_alt avg `2.852` n `240`; crypto_major avg `1.7372` n `8`; equity avg `1.0519` n `168`; fx avg `-0.0287` n `6`; index avg `0.1305` n `27`; metal avg `0.0456` n `21`; unknown avg `45.0613` n `1237`
- 24h: commodity avg `-0.7303` n `13`; crypto_alt avg `-3.2411` n `240`; crypto_major avg `-6.4028` n `8`; equity avg `1.0701` n `168`; fx avg `-0.2391` n `6`; index avg `0.0989` n `27`; metal avg `0.4835` n `21`; unknown avg `166.9559` n `993`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.056`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0529`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0454`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0449`, n `668`, weak_sample_signal
