# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T07:52:26.106910+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0485` n `13`; crypto_alt avg `-0.1852` n `240`; crypto_major avg `-0.3724` n `8`; equity avg `-0.1233` n `169`; fx avg `-0.0108` n `6`; index avg `-0.0102` n `27`; metal avg `0.0232` n `21`; unknown avg `1.7869` n `1272`
- 1h: commodity avg `-0.0978` n `13`; crypto_alt avg `-0.2028` n `240`; crypto_major avg `-0.2536` n `8`; equity avg `0.0871` n `169`; fx avg `-0.0116` n `6`; index avg `0.0227` n `27`; metal avg `0.0258` n `21`; unknown avg `110.9225` n `1256`
- 4h: commodity avg `-0.0772` n `13`; crypto_alt avg `0.8823` n `240`; crypto_major avg `0.9946` n `8`; equity avg `-0.1649` n `169`; fx avg `-0.0269` n `6`; index avg `-0.0107` n `27`; metal avg `0.0317` n `21`; unknown avg `-0.5073` n `1210`
- 24h: commodity avg `0.1449` n `13`; crypto_alt avg `4.818` n `240`; crypto_major avg `5.2958` n `8`; equity avg `-0.0197` n `169`; fx avg `-0.1063` n `6`; index avg `0.0638` n `27`; metal avg `0.0521` n `21`; unknown avg `305.7066` n `1017`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1626`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1207`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
